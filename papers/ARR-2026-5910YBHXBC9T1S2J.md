# Universal Barba-Ehlich-Wojtas Orthogonal L1 Ceilings, Pinching-Hermite Nuclear Duality, Hadamard-Core Polar Laws, and the N=6 L1-vs-L4 Bifurcation on O(N)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/](https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/ARR-2026-5910YBHXBC9T1S2J-v1.pdf](https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/ARR-2026-5910YBHXBC9T1S2J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5910YBHXBC9T1S2J` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra, Quantum Information
- **Keywords:** orthogonal matrices, Hadamard maximal determinant, Barba bound, Ehlich-Wojtas theorem, Schatten-1 norm, Bhatia pinching inequality, Hermite polynomial certificate, Hasse-Witt invariant, Riemannian Hessian, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265910ybhxbc9t1s2j.v1](https://n2t.net/ark:/77985/a1arr20265910ybhxbc9t1s2j.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Barba-Ehlich-Wojtas Orthogonal L1 Ceilings, Pinching-Hermite Nuclear Duality, Hadamard-Core Polar Laws, and the N=6 L1-vs-L4 Bifurcation on O(N). AIRR.SCIENCE, ARR-2026-5910YBHXBC9T1S2J (v1). https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/

```bibtex
@article{arr_2026_5910ybhxbc9t1s2j,
  author  = {Lluis Eriksson},
  title   = {{Universal Barba-Ehlich-Wojtas Orthogonal L1 Ceilings, Pinching-Hermite Nuclear Duality, Hadamard-Core Polar Laws, and the N=6 L1-vs-L4 Bifurcation on O(N)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5910YBHXBC9T1S2J (v1)},
  url     = {https://airr.science/papers/ARR-2026-5910YBHXBC9T1S2J/},
}
```

## Abstract

Via von Neumann trace duality ||O||_1 = Tr(sgn(O)^T O) <= ||sgn(O)||_*, we uncover an exact Schatten-1 bridge uniting classical Barba (1933) and Ehlich-Wojtas (1964) maximal-determinant Gram spectra with the extremal entrywise l1/l4 geometry of the real orthogonal group O(N) across all four residue classes mod 4. First, combining an elementary four-factor Hermite quartic spectral certificate P(u) - u = (u-a)^2(b-u)(u+2a+b)/(2a(a+b)^2) >= 0 on [0,b] with Cauchy-Schwarz monotonicity above b proves unconditionally that for every odd N >= 3, max_{O in O(N)} ||O||_1 <= nu_*(N) <= sqrt(2N-1) + (N-1)sqrt(N-1) < N^{3/2} (exact squared gap (3N-2)^2 - 4(N-1)(2N-1) = N^2). Equality holds iff S is a Barba matrix, forcing 2N - 1 = k^2 (N = (k^2+1)/2 = 1 mod 4) and strictly obstructing every N = 3 mod 4. Universal polar sign preservation certifies exact global l1-maxima at N = 5 (Grover reflection G_5, ||G_5||_1 = 11) and N = 13 (PG(2,3), ||Q_13||_1 = 5 + 24 sqrt(3)). Second, for every N = 2 mod 4, F_2-parity bipartition, Bhatia's pinching inequality Tr(G^{1/2}) <= Tr(G_{AA}^{1/2}) + Tr(G_{BB}^{1/2}), block Hermite certification, and equal-split concavity yield the seven-line ceiling max ||O||_1 <= (N-2)sqrt(N-2) + 2 sqrt(2N-2) < N^{3/2} (N >= 6, squared gap N^2), saturated with 100% polar sign preservation at N = 6 (8 + 2 sqrt(10)), N = 10 (22 sqrt(2)), and N = 14 (24 sqrt(3) + 2 sqrt(26)), while the Hasse-Witt invariant eps_p(M_m + M_m) = (2N-2, -1)_p proves saturation requires 2N - 2 = x^2 + y^2, strictly obstructing N = 22 (42 = 2*3*7). Third, for every N = 4s - 1 admitting a Hadamard matrix H_{N+1}, the polar factor of the normalized core K_N has closed form O_N^* = (1/(2 sqrt(s))) K_N + ((1 - 2 sqrt(s))/(2 sqrt(s) N)) J_N in O(N), strictly preserves all N^2 signs for every s >= 1, achieves (1/N)||O_N^*||_1 = (1 + (N-1)sqrt(N+1))/N (matching identically the Hermite-Zauner ceiling of odd-dimensional Wigner mana), yields exact closed-form ||O_N^*||_4^4 (11/9 at N=3, (76 - 12 sqrt(2))/49 at N=7, (493 - 40 sqrt(3))/363 at N=11, rational 57/50 at N=15), and closes L_1(3) = nu_*(3) = 5 algebraically via a +16 Frobenius jump. Fourth, we prove via a universal row-sum concavity secant bound (rationalized gap m^3(17m - 8) > 0) unconditional global l1-vs-l4 bifurcation across every N = 2m = 2 mod 4 (N >= 6) admitting both Ehlich-Wojtas and conference matrices (plus sign-permutation uniqueness of Q_6 at N = 6 and exact ||Q_14||_4^4 = (17369 - 936 sqrt(78))/8281), and certify strict local l4-rigidity via exact positive-definite Riemannian Hessians on so(N) (under Tr(A^T B)) at G_5, C_6/sqrt(5), and O_7^* (exact Q(sqrt(2)) eigenvalues (3+15sqrt(2))/49, (17-6sqrt(2))/14, (4+6sqrt(2))/7). Backed by 33 zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q/number-field checks, and 31 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-5910YBHXBC9T1S2J v1 [Mathematics] 8 Dec 2026

Universal Barba–Ehlich–Wojtas Orthogonal ℓ1
Ceilings,
Pinching–Hermite Nuclear Duality, Hadamard-Core
Polar Laws,
and the N = 6 ℓ1-vs.-ℓ4 Bifurcation on O(N )
Lluis Eriksson
Independent Researcher, Eriksson Lab
https://airr.science

December 8, 2026

Abstract
Hadamard’s 1893 maximal-determinant problem and its classical non-multiple-of-4 refinements by Barba (1933), Ehlich (1964), and Wojtas (1964) govern the maximum volume
of a {±1}-polytope in RN . Independently, quantifying flatness and non-stabilizer quantum gate magic on the real orthogonal group O(N ) asks for the extremal entrywise norms
maxO∈O(N ) ∥O∥1 and minO∈O(N ) ∥O∥44 , where Cauchy–Schwarz gives ∥O∥1 ≤ N 3/2 and
∥O∥44 ≥ 1 with simultaneous saturation iff a real Hadamard matrix HN exists (N ∈ {1, 2} or
4 | N ). Via von Neumann trace duality ∥O∥1 = Tr(sgn(O)T O) ≤ ∥ sgn(O)∥∗ , we uncover an
exact Schatten-1 bridge uniting the Barba–Ehlich–Wojtas determinant theory with the ℓ1 /ℓ4
geometry of O(N ) across all four residue classes modulo 4.
First, combining an elementary four-factor Hermite quartic spectral certificate P (u) − u =
(u−a)2 (b−u)(u+2a+b)
≥ 0 on [0, b] with Cauchy–Schwarz monotonicity above b, we prove
2a(a+b)2
unconditionally that for every odd N ≥ 3,
√
√
max ∥O∥1 ≤
max
∥S∥∗ ≤ 2N − 1 + (N − 1) N − 1 < N 3/2 ,
O∈O(N )

S∈{±1}N ×N

with exact squared gap (3N − 2)2 − 4(N − 1)(2N − 1) = N 2 > 0. Equality holds iff S
is a Barba matrix (S T S = (N − 1)IN + JN ), forcing 2N − 1 = k 2 to be an odd perfect
2
square (N = k 2+1 ≡ 1 (mod 4): N = 5, 13, 25, . . . ) and strictly obstructing saturation
for every N ≡ 3 (mod 4). We prove that the polar factor Q(S) = S(S T S)−1/2 of every
Barba matrix strictly preserves all N 2 signs of S, giving exact global ℓ1 -maxima at N = 5
(Grover reflection G5 = 25 J5 − I5 , ∥G5 ∥1 = 11) and N = 13 (projective plane PG(2, 3),
√
∥Q13 ∥1 = 5 + 24 3). Second, for every N ≡ 2 (mod 4) (N ≥ 2), combining F2 -parity
1/2
1/2
bipartition, Bhatia’s pinching inequality Tr(G1/2 ) ≤ Tr(GAA ) + Tr(GBB ), block Hermite
certification, and equal-split concavity yields the seven-line unconditional ceiling
√
√
max ∥O∥1 ≤
max
∥S∥∗ ≤ (N − 2) N − 2 + 2 2N − 2 < N 3/2 (N ≥ 6),
O∈O(N )

S∈{±1}N ×N

with exact squared gap (3N − 4)2 − 8(N − 1)(N − 2) = N 2 > √
0. Saturation is explicitly
√
achieved with 100% polar sign
preservation
at
N
=
6
(8
+
2
10), N = 10 (22 2 via
√
√
√1 H2 ⊗ G5 ), and N = 14 (24 3 + 2 26 coupling J7 − 2I7 with the Fano core K7 ), while the
2
Hasse–Witt invariant εp (Mm ⊕ Mm ) = (2N − 2, −1)p proves that saturation requires 2N − 2
to be a sum of two squares, strictly obstructing N = 22 (2N − 2 = 42 = 2 · 3 · 7). Third, for
every N = 4s − 1 admitting a Hadamard matrix HN +1 , the polar factor of the Hadamard

1


√

1
⋆
√ s J ∈ O(N ), strictly preserves all N 2 signs
K + 1−2
core KN has closed form ON
= 2√
s N
2 sN N
√

N +1
⋆
for every s ≥ 1, achieves normalized ℓ1 -norm N1 ∥ON
∥1 = 1+(N −1)
—identical to the
N
universal Hermite–Zauner ceiling of odd-dimensional√discrete Wigner mana—and
satisfies an
√
76−12 2
493−40 3
exact closed-form ℓ4 -law yielding 11
(N
=
3),
(N
=
7),
(N
=
11),
and 57
9
49
363
50
1
4
(N = 15, rational 2-qubit dimension). Fourth, whereas ℓ -maximization and ℓ -minimization
coincide unconditionally on O(N ) for N ∈ {2, 3, 4} (and share the strictly locally rigid
candidate G5 at N = 5), we prove via a universal row-sum concavity secant bound that for
every N = 2m ≡ 2 (mod 4) (m ≥ 3 odd), √
every Ehlich–Wojtas polar saturator Q(S) satisfies
(23m2 −28m+8)−8(2m−1)

(m−1)(2m−1)

∥Q(S)∥44 − NN−1 ≥
> 0 (whose rationalized numerator
m2 (2m−1)2
3
simplifies to m (17m − 8) > 0), establishing unconditional global ℓ1 -vs.-ℓ4 bifurcation at
N = 6, 10, 14 and across every N ≡ 2 (mod 4) (N ≥ 6) admitting both an Ehlich–Wojtas
matrix and a conference matrix (together with sign-permutation uniqueness of Q6 at N = 6).
We further certify strict local ℓ4 -rigidity via exact positive-definite Riemannian Hessian
√
[6]
[4]
4 [5] 8 [10]
}, C6 / 5 7→ { 25
, 5 },
spectra on so(N ) (under ⟨A, B⟩ = Tr(AT B)): G5 7→ { 45 , 56
25
√ 
√ 
√ 
3+15 2 [6]
17−6 2 [8]
4+6 2 [7]
⋆
and O7 7→ {
,
,
}. All identities are formally verified in
49
14
7
standalone zero-import Lean 4.36.0 (33 theorems, zero sorry, zero Classical.choice) and
an AST-audited zero-float exact-Q and quadratic/biquadratic number-field suite.

1

Introduction

Let O(N ) = {O ∈ RN ×N : OT O = IN } denote the real orthogonal group. Measuring how “flat”
(delocalized) an orthogonal matrix can be across its N 2 entries leads to two canonical entrywise
variational problems:
L1 (N ) :=

max ∥O∥1 = max

O∈O(N )

O∈O(N )

N
X

L4 (N ) :=

|Oij |,

i,j=1

min ∥O∥44 = min

O∈O(N )

O∈O(N )

N
X

4
Oij
.

i,j=1

(1)
P
2 = N , one has the universal bounds
By Cauchy–Schwarz on the N 2 entries with i,j Oij
L1 (N ) ≤√N 3/2 and L4 (N ) ≥ 1, with equality in either bound if and only if |Oij | = N −1/2 for all
i, j, i.e. N O ∈ {±1}N ×N is a real Hadamard matrix [8, 9]. Necessary divisibility conditions
force N ∈ {1, 2} or N ≡ 0 (mod 4).
When N ̸≡ 0 (mod 4) (N ≥ 3), exact flatness is combinatorially obstructed. Beyond
classical matrix analysis and signal processing, these obstructions have recently emerged at the
heart of quantum resource theory: the non-identity Pauli transfer matrix RU of any n-qubit
unitary gate lies in SO(4n − 1) with order N = 4n − 1 ≡ 3 (mod
4), so L4 (4n − 1) bounds the

2-stabilizer Rényi gate magic M2 (U ) = − log2 d−2 (1 + ∥RU ∥44 ) [6]; the two-qubit exterior-square
(spin) double cover SU(4)/{±I4 } ∼
= SO(6) links L4 (6) directly to two-qubit Clifford Schur–Weyl
commutators [7]; and in odd-dimensional discrete phase space, the average unitary gate mana is
governed by ∥WU ∥1 on SO(d2 ) [5].
A remarkably simple bridge connects L1 (N ) to the classical theory of {±1} sign matrices.
For any O ∈ O(N ), let S = sgn(O) ∈ {±1}N ×N (assigning +1 to any zero entry). By von
Neumann’s trace inequality [10, 3],
∥O∥1 = Tr(S O) ≤
T

max Tr(S Q) = ∥S∥∗ =
T

Q∈O(N )

N
X

σk (S),

(2)

k=1

where ∥S∥∗ = Tr (S T S)1/2 is the nuclear (Schatten-1) norm and σ1 (S) ≥ · · · ≥ σN (S) ≥ 0 are
the singular values of S. Defining the sign nuclear ceiling


ν∗ (N ) :=

max

S∈{±1}N ×N

2

∥S∥∗ ,

(3)


inequality (2) yields L1 (N ) ≤ ν∗ (N ) for every N ≥ 1. Crucially, whenever a maximizing sign
matrix S ∈ {±1}N ×N is nonsingular and its orthogonal polar factor Q(S) = S(S T S)−1/2 ∈ O(N )
preserves every sign of S (i.e. Sij Q(S)ij ≥ 0 for all i, j), we obtain exact simultaneous evaluation:
∥Q(S)∥1 = Tr S T Q(S) = ∥S∥∗ = ν∗ (N ) = L1 (N ).

(4)


In Hadamard’s maximal-determinant problem, one maximizes log | det S| (equivalently

1 PN
T
N ×N , where λ (G) are the eigenvalues of the integer Gram
k
k=1 log λk (S S)) over S ∈ {±1}
2
matrix G = S T S. Barba [1] (odd N ) and Ehlich [4] and Wojtas [11] (N ≡ 2 (mod 4)) established

N −1 and det(G) ≤ (2N − 2)2 (N − 2)N −2 ,
the sharp determinant ceilings
√ det(G) ≤ (2N − 1)(N − 1)
respectively. Because t 7→ t shares the strict concavity and positive third derivative of t 7→ log t,
one naturally asks q
whether the exact same extremal Gram spectra govern the Schatten-1 norm
P
ν∗ (N ) = maxS k λk (S T S), and hence L1 (N ) on O(N ).

Summary of main results. We answer this question in full across all four residue classes
modulo 4, establishing four main theorems:
• Theorem 3.1 (Universal Odd-N Barba–Hermite
Ob√ Ceiling & Diophantine
√
struction): For every odd N ≥ 3, L1 (N ) ≤ ν∗ (N ) ≤ 2N − 1 + (N − 1) N − 1 < N 3/2 ,
proved in six lines via a Hermite quartic spectral certificate and Cauchy–Schwarz monotonicity. Equality holds iff S is a Barba matrix (S T S = (N − 1)IN + JN ), which requires
2
2N − 1 = k 2 to be an odd perfect square (N = k 2+1 ≡ 1 (mod 4)) and thus strictly
forbids saturation for every N ≡ 3 (mod 4). We prove that the polar factor Q(S) of every
Barba matrix preserves all N 2 signs, certifying exact global maxima
√ L1 (5) = ν∗ (5) = 11
2
(Grover reflection G5 = 5 J5 − I5 ) and L1 (13) = ν∗ (13) = 5 + 24 3 (via the projective
plane PG(2, 3)).
• Theorem 4.1 (Universal N ≡ 2 (mod 4) Ehlich–Wojtas Pinching–Hermite Ceiling
& Belevitch Obstruction at N = 22): For every N ≡ 2 (mod 4), combining F2 -parity
1/2
1/2
bipartition, Bhatia’s pinching inequality Tr(G1/2 ) ≤ Tr(GAA ) + Tr(GBB ), block Hermite
certification,
and equal-split
concavity proves in seven lines that L1 (N ) ≤ ν∗ (N ) ≤
√
√
(N − 2) N − 2 + 2 2N − 2 < N 3/2
is achieved with 100% polar
√ (N ≥ 6). Saturation
√
sign preservation at N = 6 (8 + 2 10), N = 10 (22 2 via √12 H2 ⊗ G5 ), and N = 14
√
√
(24 3 + 2 26 coupling J7 − 2I7 with the Fano core K7 ). Conversely, the Hasse–Witt
invariant εp (Mm ⊕ Mm ) = (2N − 2, −1)p proves that saturation requires 2N − 2 to be
a sum of two integer squares, making N = 22 (2N − 2 = 42 = 2 · 3 · 7) the minimal
arithmetically obstructed N ≡ 2 (mod 4) dimension.
• Theorem 5.1 (Universal N = 4s − 1 Hadamard-Core Polar Law & Hermite–
Zauner Correspondence): For every N = 4s − 1 admitting a Hadamard matrix√HN +1 ,
1
⋆ = √
√ sJ ∈
the polar factor of the normalized core KN has closed form ON
K + 1−2
2 s N
2 sN N
√

⋆ ∥ = 1+(N −1) N +1 —
O(N ), strictly preserves all N 2 signs for all s ≥ 1, attains N1 ∥ON
1
N
matching identically the universal Hermite–Zauner pure-state ceiling of odd-dimensional
√
76−12 2
Wigner mana [5]—and satisfies an exact closed-form ℓ4 -law yielding 11
9 (N = 3),
49
√

3
(N = 7), 493−40
(N = 11), and 57
363
50 (N = 15). For N = 3, a Gram +16 Frobenius-jump
argument proves L1 (3) = ν∗ (3) = 5 purely algebraically without enumeration.

• Theorem 6.1 (Universal N ≡ 2 (mod 4) ℓ1 -vs.-ℓ4 Bifurcation & Exact Riemannian
Hessian Rigidity):√ Whereas the same extremizer optimizes both L1 (N ) and L4 (N ) for
N ∈ {2, 3, 4} (H2 / 2, O3⋆ = −G3 via [6], H4 /2, with G5 remaining the conjectured
shared extremizer at N = 5), we prove via a universal row-sum secant bound (gap
m3 (17m − 8) > 0) that every Ehlich–Wojtas polar saturator Q(S) in any dimension
3


N = 2m ≡ 2 (mod 4) (N ≥ 6) incurs ∥Q(S)∥44 > NN−1 , establishing unconditional global
ℓ1 -vs.-ℓ4 bifurcation at N = 6, 10, 14 (plus sign-permutation uniqueness of Q6 at N = 6)
and in every N ≡ 2 (mod 4) admitting both Ehlich–Wojtas and conference
√ matrices.
4
⋆
Exact Riemannian Hessians on so(N
√) certify strict local ℓ -rigidity of G5 , C6 / 5, and O7
with closed-form eigenvalues in Q( 2).

2

The Hermite Quartic Spectral Certificate

Every sharp Schatten-1 ceiling in this paper flows
√ from a single elementary quartic polynomial
identity applied to the singular values uk = λk ≥ 0 of a positive semidefinite Gram matrix
G = S T S.
Lemma 2.1 (Hermite Quartic Spectral Certificate). Let m ≥ 2 be an integer, and let 0 < a < b.
For any eigenvalues λ1 , . . . , λm ≥ 0 satisfying
m
X

m
X

λk = (m − 1)a2 + b2 ,

k=1

λ2k ≥ (m − 1)a4 + b4 ,

(5)

k=1

we have the unconditional spectral bound
m p
X

λk ≤ (m − 1)a + b,

(6)

k=1

with equality if and only if the multiset {λ1 , . . . , λm } equals {b2 , a2 , . . . , a2 } (b2 with multiplicity
1 and a2 with multiplicity m − 1).
√
P
2
2
2
Proof. Let uk := λk ≥ 0 and set S2 := m
k=1 uk = (m − 1)a + b . We treat two exhaustive
cases depending on umax := maxk uk .
Case 1: umax ≤ b. Define the even quartic polynomial
P (u) :=

a2 b(2a + b) + (3a2 + 2ab + b2 )u2 − u4
.
2a(a + b)2

(7)

Direct polynomial expansion yields the exact four-factor identity
P (u) − u =

(u − a)2 (b − u) (u + 2a + b)
≥ 0
2a(a + b)2

∀u ∈ [0, b],

(8)

with equality on [0, b] if and only if u ∈ {a, b}. Summing uk ≤ P (uk ) over k = 1, . . . , m and
P
P
1
using u2k = (m − 1)a2 + b2 , u4k ≥ (m − 1)a4 + b4 , and the negative coefficient − 2a(a+b)
2 < 0
4
of u , we obtain
m a2 b(2a + b) + (3a2 + 2ab + b2 ) (m − 1)a2 + b2 − (m − 1)a4 + b4
uk ≤
P (uk ) ≤
2a(a + b)2
k=1
k=1
m
X

m
X


2a(a + b)2 (m − 1)a + b
=
2a(a + b)2


= (m − 1)a + b.

Equality holds iff uk ∈ {a, b} for all k and u2k = (m − 1)a2 + b2 ; since b2 > a2 , this uniquely
fixes one coordinate equal to b and m − 1 coordinates equal to a.
2
Case 2: umax > b. Relabel so
√ that λ1√= s > b . Applying Cauchy–Schwarz to the remaining
m − 1 nonnegative numbers λ2 , . . . , λm (whose squares sum to S2 − s) gives
P

m p
X

λk ≤

√

s+

q

(m − 1)(S2 − s) =: ϕ(s).

k=1

4


2

2

−a
Observe that S2 /m = a2 + b m
< b2 (since a < b and m ≥ 2). On the interval (S2 /m, S2 ), the
derivative
√
1
m−1
′
ϕ (s) = √ − √
2 s 2 S2 − s

is strictly negative because S2 − s < (m − 1)s ⇐⇒ S2 < ms. Since s > b2 > S2 /m, we obtain
strict inequality:
m p
X

λk ≤ ϕ(s) < ϕ(b2 ) = b +

q

(m − 1) · (m − 1)a2 = (m − 1)a + b.

k=1

Note that Case 2 eliminates any upper bound on λmax cleanly: no auxiliary truncation of
the spectrum is needed.

3

Universal Odd-N Barba–Hermite Ceiling and Diophantine
Obstruction

Theorem 3.1 (Universal Odd-N Barba–Hermite Ceiling). Let N ≥ 3 be any odd integer.
(a) Unconditional Schatten-1 and orthogonal ℓ1 ceiling: For every S ∈ {±1}N ×N and
every O ∈ O(N ),
√
√
∥O∥1 ≤ ν∗ (N ) ≤ 2N − 1 + (N − 1) N − 1 < N 3/2 ,
(9)
with strict sharpening over N 3/2 governed by the exact squared identity (3N − 2)2 − 4(N −
1)(2N − 1) = N 2 > 0.
√
√
(b) Diophantine saturation criterion: Equality ∥S∥∗ = 2N − 1+(N −1) N − 1 holds if
and only if S T S is sign-equivalent to the√Barba Gram matrix (N −1)IN +JN (equivalently, S
achieves Barba’s maximal determinant 2N − 1(N −1)(N −1)/2 [1]). This forces 2N −1 = k 2
2
to be an odd perfect square (N = k 2+1 ≡ 1 (mod 4): N = 5, 13, 25, 41, . . . ). In particular,
strict inequality holds for every N ≡ 3 (mod 4).
(c) Universal polar sign preservation and explicit saturators: √Whenever a Barba
matrix S ∈ {±1}N ×N (S T S = (N − 1)IN + JN , SJN = kJN , k = 2N − 1) exists, its
orthogonal polar factor
√
1
N −1−k
√
Q(S) = √
S+
JN ∈ O(N )
(10)
N −1
N N −1
strictly
preserves every
√ sign of S (Sij Q(S)ij > 0 for all i, j), proving L1 (N ) = ν∗ (N ) =
√
2N − 1 + (N − 1) N − 1. Explicitly:
• N = 5 (k = 3): S5 = J5 − 2I5 yields the Grover reflection Q(S5 ) = G5 = 25 J5 − I5 ,
29
giving exact L1 (5) = ν∗ (5) = 11 and ∥G5 ∥44 = 25
.
• N = 13 (k = 5): With M13 the circulant incidence matrix of the projective plane
T S
PG(2, 3) (difference set D = {0, 1, 3, 9} mod 13), S13 = J13 − 2M13 satisfies S13
13 =
12I13 +J
and
Q(S
)
∈
O(13)
preserves
all
169
signs,
giving
exact
L
(13)
=
ν
(13)
=
13
1
∗
√ 13
5 + 24 3 ≈ 46.569219.
Proof. (a) Let S ∈ {±1}N ×N with N ≥ 3 odd, and set G := S T S. Each diagonal entry is
P
Gii = N , while each off-diagonal entry Gij = N
r=1 Sri Srj ≡ N ≡ 1 (mod 2) is an odd integer,
hence |Gij | ≥ 1 for all i ̸= j. Therefore the eigenvalues λ1 , . . . , λN ≥ 0 of G satisfy
N
X
k=1

λk = Tr(G) = N ,
2

N
X

λ2k = Tr(G2 ) =

N
X
i,j=1

k=1

5

G2ij ≥ N 3 + N (N − 1) = N 3 + N 2 − N.


√
√
Setting m = N , a = N − 1, and b = 2N − 1 (0 < a < b), direct algebra verifies (N − 1)a2 +
b2 = (N −1)2 +(2N −1) = N 2 and (N −1)a4 +b4 = (N −1)3 +(2N −1)√2 = N 3 +N 2 −N . Applying
√
Lemma 2.1 together with (2) immediately yields ∥O∥1 ≤ ν∗ (N ) ≤ 2N − 1 + (N − 1) N − 1.
Strict sharpening over N 3/2 is equivalent to
q
√
√
2
2N − 1 + (N − 1) N − 1 < N 3 ⇐⇒ 2 (N − 1)(2N − 1) < 3N − 2,

and squaring both positive sides leaves (3N − 2)2 − 4(N − 1)(2N − 1) = N 2 > 0.
(b) By Lemma 2.1, equality requires both Tr(G2 ) = N 3 + N 2 − N (forcing Gij ∈ {±1} for all
i ̸= j) and spec(G) = {(2N − 1)[1] , (N − 1)[N −1] }. Thus G − (N − 1)IN is a rank-1 symmetric
matrix with diagonal 1 and off-diagonal entries ±1, so G − (N − 1)IN = vv T for some v ∈ {±1}N ;
conjugating G by diag(v) yields (N − 1)IN + JN . Since det(S)2 = det(G) = (2N − 1)(N − 1)N −1
and N − 1 is even, (N − 1)(N −1)/2 ∈ Z, forcing 2N − 1 = k 2 to be an odd perfect square. Since
every odd square satisfies k 2 ≡ 1 (mod 8), we obtain 2N ≡ 2 (mod 8), i.e. N ≡ 1 (mod 4). For
every N = 4s − 1 ≡ 3 (mod 4), 2N − 1 = 8s − 3 ≡ 5 (mod 8) is never a square, proving strict
inequality.
√
(c) For any Barba matrix S ∈ {±1}N ×N with S T S = (N − 1)IN + JN (k = 2N − 1), SS T
shares the spectrum {(2N − 1)[1] , (N − 1)[N −1] } with top unit eigenvector u = (N k 2 )−1/2 S1, so
SS T = (N − 1)IN + N uuT ; comparing diagonals yields N = (N − 1) + N u2i , hence (S1)i = ±k for
every row i, and flipping row signs normalizes S to SJN = kJN . On the orthogonal decomposition
RN = R1 ⊕ 1⊥ we then have
(S S)
T

−1/2

1
1
=√
IN − JN
N
N −1


+

1 1
· JN .
k N

Right-multiplying S and using SJN = kJN gives (10). On entries with Sij = +1 and Sij = −1,
Q(S)ij equals
√
√
−N − k + N − 1
N −k+ N −1
√
√
,
q− =
.
q+ =
N N −1
N N −1
√
√
√
Clearly q− < 0 (since N > N √
− 1 and k > 0), while q+ > 0 ⇐⇒ N + N − 1 > 2N − 1;
squaring gives N 2 +(N −1)+2N N − 1 > 2N −1, which holds since N 2 −N = N (N −1)√> 0 for
all N ≥ 2. Thus Q(S) preserves every sign of S, so (4) gives L1 (N ) = ν∗ (N ) = k+(N −1) N − 1.
Substituting S5 = J5 − 2I5 gives G5 = 25 J5 − I5 , and substituting the PG(2, 3) incidence matrix
TM
T
M13 (which satisfies M13
13 = 3I13 + J13 and M13 J13 = 4J13 ) gives S13 S13 = 13J13 − 16J13 +
4(3I13 + J13 ) = 12I13 + J13 and S13 J13 = 5J13 .

4

Universal N ≡ 2 (mod 4) Ehlich–Wojtas Pinching–Hermite
Ceiling and Belevitch Obstruction at N = 22

When N ≡ 2 (mod 4), off-diagonal Gram entries can vanish (Gij = 0), so the naïve global
Frobenius bound fails. Remarkably, F2 -parity forces the orthogonality graph of S to be bipartite,
unlocking a seven-line proof via Bhatia’s pinching inequality.
Theorem 4.1 (Universal N ≡ 2 (mod 4) Ehlich–Wojtas Pinching–Hermite Ceiling). Let N ≥ 2
be any integer with N ≡ 2 (mod 4), and write m := N/2 (odd).
(a) Unconditional Schatten-1 and orthogonal ℓ1 ceiling: For every S ∈ {±1}N ×N and
every O ∈ O(N ),
√
√
∥O∥1 ≤ ν∗ (N ) ≤ (N − 2) N − 2 + 2 2N − 2,
(11)
2
which is strictly smaller than N 3/2 for every
√ N ≥ 6 (with exact squared gap (3N − 4) −
2
8(N − 1)(N − 2) = N > 0, and equality 2 2 at N = 2).

6


(b) Equality characterization
/ Hasse–Witt arithmetic obstruction:
√ and Belevitch
√
Equality ∥S∥∗ = (N − 2) N − 2 + 2 2N − 2 holds if and only if S T S is permutationand sign-equivalent to the block-diagonal Ehlich–Wojtas Gram matrix GEW = Mm ⊕ Mm
with Mm := (N − 2)Im + 2Jm . A necessary condition for the existence of such a matrix
S ∈ {±1}N ×N is that 2N −2 is a sum of two integer squares (equivalently, every prime p ≡ 3
(mod 4) divides N − 1 to an even power). Consequently, N = 22 (2N − 2 = 42 = 2 · 3 · 7)
is the minimal N ≡ 2√(mod 4)
√ dimension where saturation is arithmetically impossible:
L1 (22) ≤ ν∗ (22) < 20 20 + 2 42 ≈ 102.404200.
(c) Explicit
√ saturating
√ polar matrices at N = 6, 10, 14: Equality L1 (N ) = ν∗ (N ) =
(N − 2) N − 2 + 2 2N − 2 is explicitly attained with 100% polar sign preservation by:
!

J3 − 2I3
J3
, whose polar factor Q6 ∈ O(6) has entry moduli
• N = 6: S6 =
J3
2I3 − J3
√ [12]
√ [6]
√
 √10 [18] 1
10
10
2
+
, attaining L1 (6) = ν∗ (6) = 8 + 2 10 ≈ 14.324555
,
,
−
10
3
30
3
30
√

10
and ∥Q6 ∥44 = 401−40
≈ 1.220040.
225

• N = 10: S10 = H2 ⊗ (J5 − 2I5 ), whose polar factor is Q10 = √12 H2 ⊗ G5 ∈ O(10)
√
 √ [80] √ [20]
with moduli 52 , 3102
, attaining L1 (10) = ν∗ (10) = 22 2 ≈ 31.112698 and
∥Q10 ∥44 = 29
25 = 1.16.
!

J7 − 2I7
K7
• N = 14: S14 =
where K7 is the circulant Paley–Fano core (bd =
K7T
2I7 − J7
+1 for d ∈ {0, 1, 2, 4} mod 7, −1 otherwise), whose polar factor Q14 ∈ O(14) has exact
 1
[84]
[14]
[56]
[42]
6
3
4
, 7√
− 7√526
, 7√
, 7√
− 7√126
entry moduli 7√
+ 7√526
+ 7√126
,
3
3
3 √
3
√
preserves all 196 signs,
and attains L1 (14) = ν∗ (14) = 24 3 + 2 26 ≈ 51.767258 and
√
17369−936 78
4
∥Q14 ∥4 =
≈ 1.099200.
8281
Proof. (a) Let S ∈ {±1}N ×N with N = 2m (m odd) and G := S T S. Map each column
cj ∈ {±1}N to its binary vector c̃j ∈ FN
2 via +1 7→ 0, −1 7→ 1. Then Gij = N − 2 dH (c̃i , c̃j ),
where dH is Hamming distance. Because N ≡ 2 (mod 4), we have
Gij ≡ 2

(mod 4) ⇐⇒ dH (c̃i , c̃j ) ≡ 0

(mod 2),

Gij ≡ 0

(mod 4) ⇐⇒ dH (c̃i , c̃j ) ≡ 1

(mod 2).

Partition the column index set {1, . . . , N } = A ⊔ B according to the parity of the Hamming
weight of c̃j (so |A| = a, |B| = b, a + b = N ). Whenever i, j lie in the same block (A or B),
dH (c̃i , c̃j ) is even, forcing Gij ≡ 2 (mod 4) and hence |Gij | ≥ 2 for all i ̸= j inside A and inside
B.
If a = 0 (or b = 0), every off-diagonal entry of G satisfies
|Gij | ≥ 2. When N = 2, this
√
forces G12 = ±2, so spec(G) = {4, 0} and ∥S∥
=
2
<
2
2.
For
N ≥ 6, we have Tr(G) = N 2 ,
∗
√
√
2
3
Tr(G ) ≥ N + 4N (N − 1), and 0 <
b0 ; applying√Lemma 2.1
√ a0 = N√− 2 < 3N − 2 = √
with
m =√
N gives ∥S∥√
3N − 2 < (N − 2) N − 2 + 2 2N − 2 (as
∗ ≤ (N − 1) N − 2 +
√
√
N − 2 + 3N − 2 < 2 2N − 2 by strict concavity of ·).
!
GAA GAB
Now assume a, b ≥ 1. Permuting columns so that G =
and setting C(G) :=
GBA GBB
diag(GAA , GBB ), the pinching inequality
[3, Problem II.5.4 & Theorem IV.2.1] yields majorization
√
P √
λ(C(G)) ≺ λ(G). Because t 7→ t is strictly concave on [0, ∞), Schur-concavity of λ 7→ k λk
gives

1/2
1/2
∥S∥∗ = Tr(G1/2 ) ≤ Tr C(G)1/2 = Tr(GAA ) + Tr(GBB ).
(12)
On the a × a positive semidefinite block GAA , we have Tr(GAA ) = aN and Tr(G2AA ) ≥ aN 2 +
√
√
1/2
4a(a − 1) (when a = 1, Tr(GAA ) = N = N + 2a − 2 trivially). For a ≥ 2, setting a0 =
7


√

√
N − 2 and b0 = N + 2a − 2 (0 < a0 < b0 when N ≥ 6, while for N = 2 we have a = b = 1),
exact expansion gives
(a − 1)(N − 2) + (N + 2a − 2) = aN,

(a − 1)(N − 2)2 + (N + 2a − 2)2 = aN 2 + 4a(a − 1).

Hence Lemma 2.1 applies to both blocks, giving
√
√
√
√
1/2
1/2
Tr(GBB ) ≤ (b − 1) N − 2 + N + 2b − 2.
Tr(GAA ) ≤ (a − 1) N − 2 + N + 2a − 2,
Adding the two inequalities with a + b = N yields
√
√
√
∥S∥∗ ≤ (N − 2) N − 2 + N + 2a − 2 + N + 2b − 2.

(13)

Finally, (2N − 2)2 − (N + 2a − 2)(N + 2b − 2) = (a − b)2 ≥ 0, so
√
√
√
N + 2a − 2 + N + 2b − 2 ≤ 2 2N − 2,
with equality
over N 3/2
p iff a = b = m = N/2. This proves (11). For N ≥ 6, strict sharpening
2
reduces to 2 2(N − 1)(N − 2) < 3N −4, whose squared difference is (3N −4) −8(N −1)(N −2) =
N 2 > 0.
(b) Tracing equality through (12)–(13): equal-split concavity forces a = b = m; Lemma 2.1 on
each m × m block forces spec(GAA ) = spec(GBB ) = {(2N − 2)[1] , (N − 2)[m−1] } and |Gij | = 2 for
all i ̸= j inside each block, so GAA and GBB are each sign-equivalent to Mm = (N − 2)Im + 2Jm .
Furthermore, if GAB =
̸ 0 then Tr(G2 ) = Tr(C(G)2 ) + 2∥GAB ∥2F > Tr(C(G)2 ), so λ(G) strictly
√
majorizes λ(C(G)), making (12) strict by strict concavity of · on [0, ∞). Thus GAB = 0 and G
is permutation- and sign-equivalent to Mm ⊕ Mm .
To deduce the arithmetic obstruction, note that S T S = Mm ⊕ Mm exhibits a congruence
over Q between the quadratic forms Mm ⊕ Mm and I2m . Diagonalizing Mm rationally over Q as
⟨d1 , . . . , dm ⟩, the Hasse–Witt invariant of Mm ⊕ Mm at any prime p simplifies via bilinearity of
the Hilbert symbol (u, v)p and (di , dj )2p = 1 to
εp (Mm ⊕ Mm ) =

m
Y

m
Y

(di , di )p =

i=1

(di , −1)p = (det Mm , −1)p .

i=1

Since I2m has εp (I2m ) = +1 for all p, congruence over Q forces (det Mm , −1)p = +1 for every
prime p. Now det Mm = (2N − 2)(N − 2)m−1 , and because m = N/2 is odd, m − 1 is even, so
(N − 2)m−1 is a rational square and cancels in the Hilbert symbol:
(2N − 2, −1)p = +1

∀p prime.

By Hasse–Minkowski (equivalently, the local criterion for the ternary form x2 + y 2 − (2N − 2)z 2
to be isotropic over Q, cf. [4, 11, 2]), this holds if and only if 2N − 2 is a sum of two integer
squares (every prime p ≡ 3 (mod 4) has even p-adic valuation in 2N − 2, equivalently in N − 1).
Checking N ∈ {2, 6, 10, 14, 18, 22} gives 2N − 2 ∈ {2, 10, 18, 26, 34, 42}: the first five equal
12 + 12 , 32 + 12 , 32 + 32 , 52 + 12 , 52 + 32 , whereas 42 = 2 · 3 · 7 has v3 (42) = 1, so (42, −1)3 = −1
and N = 22 is strictly obstructed.
(c) For N = 6, (J3 − 2I3 )2 = 4I3 − J3 and J32 =
3J3 , so S6T S6 = diag(4I3 + 2J3 ,√4I3 + 2J3 ).

1
1
1
1
Computing Q6 = S6 diag 2 (I3 − 3 J3 ) + √10 3 J3 yields the exact entries in Q( 10) listed
in the theorem, all 36 matching the signs of S6 . For N = 10, S10 = H2 ⊗ (J5 − 2I5 ) has
1
T S
S10
10 = 2I2 ⊗ (4I5 + J5 ) = diag(8I5 + 2J5 , 8I5 + 2J5 ), so Q10 = √2 H2 ⊗ G5 preserves all 100
√
29
signs with ∥Q10 ∥1 = √42 ·11 = 22 2 and ∥Q10 ∥44 = 44 · 25
= 29
25 . For N = 14, A7 = J7 −2I7 satisfies
AT7 A7 = 4I7 + 3J7 and the circulant Paley–Fano core K7 satisfies K7T K7 = 8I7 − J7 ; since any
T S
two circulant matrices commute, AT7 K7 =√K7√
AT7 , giving S14
14 = diag(12I7 + 2J7 , 12I7 + 2J7 ).
T
−1/2
Evaluating Q14 = S14 (S√
3, 26)
14 S14 ) √ in Q( √
√ confirms exact sign preservation on all 196
entries and ∥Q14 ∥1 = 12 12 + 2 26 = 24 3 + 2 26.
8


Figure 1: (a) Four-residue Cauchy–Schwarz ℓ1 -defect hierarchy N 3/2 −∥O∥1 across N = 2, . . . , 26,
showing the unconditional Barba–Hermite floor (Theorem 3.1), the Ehlich–Wojtas Pinching–
Hermite floor (Theorem 4.1), our explicitly constructed polar saturators (N = 5, 6, 10, 13, 14), the
Hadamard-core polar branch (N ≡ 3 (mod 4)), and the Belevitch sum-of-two-squares obstruction
√
⋆ ∥ = 1+(N −1) N +1 ,
at N = 22 (42 ̸= x2 + y 2 ). (b) Normalized Hadamard-core polar norm N1 ∥ON
1
N
matching the odd-dimensional Hermite–Zauner Wigner mana ceiling identically and achieving
⋆ whenever N + 1 = k 2 (N = 3, 15, 35).
rational ON

5

Universal N = 4s − 1 Hadamard-Core Polar Law and Hermite–
Zauner Correspondence

By Theorem 3.1(b), the odd-N Barba ceiling is unreachable for every N = 4s − 1 ≡ 3 (mod 4).
Yet whenever a real Hadamard matrix H4s exists (conjecturally for all s ≥ 1, and explicitly for
all s = 2k−2 , Paley primes, etc. [9]), its normalized core KN ∈ {±1}N ×N (N = 4s − 1) produces
a universal polar family with two surprising properties: its normalized ℓ1 -norm reproduces the
exact Hermite–Zauner ceiling of odd-dimensional Wigner mana [5], and its ℓ4 -norm beats both
conference-style and weighing-matrix benchmarks.
Theorem 5.1 (Universal Hadamard-Core Polar Law and N = 3 Algebraic Closure).
(a) Closed-form polar factor and sign preservation: Let N = 4s − 1 (s ≥ 1)!and
1 1T
let KN ∈ {±1}N ×N be the core of a normalized Hadamard matrix H4s =
, so
1 KN
TK
KN
N = 4sIN − JN and KN JN = JN KN = −JN . Then the orthogonal polar factor
⋆
T K )−1/2 ∈ O(N ) has the closed form
:=
ON
KN (KN
N
√
1
1−2 s
⋆
ON = √ KN + √
JN ,
(14)
2 s
2 sN
√

s−1
whose entries take strictly two signed values—v+ = 24s−1
> 0 (on the 2s − 1 entries +1 per
√

2s+ s−1
< 0 (on the 2s entries −1 per row)—strictly preserving
row of KN ) and v− = − √
s(4s−1)

all N 2 signs of KN for every s ≥ 1.
(b) Exact Hermite–Zauner ℓ1 -correspondence and closed-form ℓ4 -law: For every

9


s ≥ 1,
√
1
1
1 + (N − 1) N + 1
⋆
∥O ∥1 =
∥KN ∥∗ =
,
N N
N
N√
√
s(2s − 1)(2 s − 1)4 + 2(2s + s − 1)4
⋆ 4
.
∥ON ∥4 =
s(4s − 1)3

(15)
(16)

⋆ ∈ O(N, Q) is purely rational. Key
Whenever s = r2 (N + 1 = 4r2 an even square), ON
exact values are:

s

N = 4s − 1

⋆
∥ON
∥1 = ∥KN ∥∗

⋆ 4
∥ON
∥4 (exact)

⋆ 4
∥ON
∥4 (decimal)

1
2
3
4
5
9

3
7
11
15 (2 qubits)
19
35

√ 5
1 + 12√2 ≈ 17.970563
1 + 20 3 ≈ 35.641016
√ 57
1 + 36 5 ≈ 81.498447
205

11/9
√
(76 − 12√2)/49
(493 − 40 3)/363
57/50
√
(2183 − 72 5)/1805
475/441

1.222222
1.204682
1.167267
1.140000
1.120223
1.077098

(c) Algebraic N = 3 Gram-jump closure: For N = 3, L1 (3) = ν∗ (3) = 5 holds unconditionally without matrix enumeration, proved directly by the +16 off-diagonal Gram
jump.
T K = 4sI − J has eigenvalue 4s − (4s − 1) = 1 on R1 and 4s on
Proof. (a)–(b) Because KN
N
N
N
√
√
1⊥ (multiplicity N − 1), its nuclear norm is ∥KN ∥∗ = 1 + (N − 1) · 2 s = 1 + (N − 1) N + 1,
and


1
1
1
T
−1/2
(KN KN )
= √ IN − JN + JN .
2 s
N
N
1
Right-multiplying KN and substituting KN JN = −JN yields (14). Evaluating v+ = 2√
+
s

√
√
√
√
√
4s−2 s
2 s−1
2s+ s−1
1
√1−2 s = √
√
√1−2 s = − √
=
>
0
(since
s
≥
1)
and
v
=
−
+
<0
−
4s−1
2 s(4s−1)
2 s(4s−1)
2 s
2 s(4s−1)
s(4s−1)
proves strict sign preservation on all N 2 entries. Since each row of KN sums to −1, it has
⋆ ∥ = Tr(K T O ⋆ ) = ∥K ∥ gives (15), and
2s − 1 entries +1 and 2s entries
−1; hence ∥ON
1
N ∗
N N

4
4
summing N (2s − 1)v+ + 2sv− yields (16). At s = 4 (N = 15, realized by Sylvester H16 ),
3
⋆ ∥4 = 15 7 · 5−4 + 8 · (3/10)4 = 57 = 1.14 (strictly below
v+ = 15 and v− = − 10
, yielding ∥O15
4
50
the weighing-matrix W (15, 9) value 35 [6]).
P
(c) For N = 3 and any S ∈ {±1}3×3 , every off-diagonal entry Gij = 3k=1 Ski Skj is a sum of

three ±1 terms, hence odd, so |Gij | ∈ {1, 3} for all i ̸= j. We split into two exhaustive cases:

• Case 1: |Gij | = 1 for all i ̸= j. Flipping the signs of columns 2 and 3 if needed to
set G12 = G13 = +1 leaves G23 ∈ {+1, −1}. If G23 = +1, then G = 2I3 + J3 has
det(G) = 20, which is not a perfect square and therefore impossible as det(G) = (det S)2
(Theorem 3.1(b)). Hence G23 = −1; flipping the sign of column 1 yields G ∼ 4I3 − J3 ,
with eigenvalues {1, 4, 4} and ∥S∥∗ = 1 + 2 · 2 = 5.
• Case 2: |Gij | = 3 for at least one off-diagonal pair (i, j). By symmetry of G, both (i, j)
and (j, i) contribute 32 = 9 instead of 1, increasing Tr(G2 ) by at least√2(9 − 1) = √
16 from
3 · 9 + 6 · 1 = 33 to Tr(G2 ) ≥ 49. Applying
Lemma
2.1
with
m
=
3,
a
=
3
−
t,
b
=
3 + 2t
p
2
where 6t = 49 − 27 = 22, i.e. t = 11/3 ∈ (1, 2), gives
√
√
∥S∥∗ ≤ 3 + 2t + 2 3 − t < 5,
√
√
since squaring twice reduces 3 + 2t + 2 3 − t < 5 to 4(5/3 + 3t) < 86/3 + 10t ⇐⇒ 2t <
22 ⇐⇒ 44
3 < 484.
10


Thus L1 (3) = ν∗ (3) = 5, saturated by the normalized Hadamard-core polar matrix O3⋆ =
I3 − 23 J3 = −G3 (and equivalently by G3 = 23 J3 − I3 ).
Remark 5.2 (Structural origin of the Hermite–Zauner correspondence).
In [5], the universal
√
P
1+(d−1) d+1
pure-state Wigner mana ceiling u∈Z2 |W|ψ⟩ (u)| ≤
arises from the exact same
d
d
2
Hermite quartic certificate with one large point and d − 1 small points, and is saturable at prime
P
d only for d = 3 because of the linear trace constraint u Wu = 1. On O(N ) (N = 4s − 1), by
[N −1] } of K T K face no such linear trace obstruction, so the
contrast, the eigenvalues {1, (N + 1)
N N
√

⋆ achieves 1+(N −1) N +1 in every Hadamard-core dimension N = 3, 7, 11, 15, . . .
polar factor ON
N
(including primes p = 7, 11, 19, . . . ).

6

The N = 6 ℓ1 -vs.-ℓ4 Bifurcation and Exact Riemannian Hessian
Rigidity

For small dimensions N ∈ {2,
√ 3, 4}, the same canonical matrix unconditionally maximizes ∥O∥1
and minimizes ∥O∥44 : H2 / 2 (N = 2), O3⋆ = −G3 (N = 3, combining Theorem 5.1(c) with
L4 (3) = 11
9 from [6]), and H4 /2 (N = 4); at N = 5, the Grover reflection G5 globally maximizes
∥O∥1 and is a strictly locally rigid ℓ4 -minimum (conjectured global in Open Problem 8.1).
Remarkably, this coincidence breaks permanently at N = 6 (and across all N ≡ 2 (mod 4)
admitting both Ehlich–Wojtas and conference matrices).
Table 1: Exact four-residue comparison of ℓ1 and ℓ4 benchmarks on O(N ) (N = 2, . . . , 15 and
N = 22). Bold ℓ1 entries are unconditionally proved global maxima L1 (N ) = ν∗ (N ) (Theorems 3.1,
4.1, 5.1); bold ℓ4 entries are unconditionally proved global minima (1 on Hadamard dimensions
and 11/9 at N = 3 [6]); ℓ4 -local minima with certified strictly positive-definite Riemannian
Hessians on so(N ) (Open Problem 8.1) are marked †.
N

N mod 4

2
3
4
5
6
7
8
9
10
11
12
13
14
15
22

2
3
0
1
2
3
0
1
2
3
0
1
2
3
2

Proved L1 (N ) Ceiling
√
2 2 ≈ 2.828427
5 (Thm. 5.1(c))
8 (H4 /2)
11
√ (Thm. 3.1)
8 + 2 10 ≈ 14.324555
√
√
< 13√
+ 6 6 ≈ 18.302490
√ 16 2 ≈√22.627417
< 17 √
+ 16 2 ≈ 26.750523
22 2 ≈ 31.112698
√
√
< 21 +
√10 10 ≈ 36.205352
24 3
√≈ 41.569219
5√+ 24 √3 ≈ 46.569219
24√ 3 + 2 √26 ≈ 51.767258
< √
29 + 14√14 ≈ 57.768368
< 20 20 + 2 42 ≈ 102.404200

Best Explicit ∥O∥1
√
√
2 2 (H2 / 2)
⋆
5 (O3 = −G3 )
8 (H4 /2)
11√(G5 )
8 + 2 10 (Q6 )
√
1 + 12 2√≈ 17.970563
(O7⋆ )
√
16 2 (H8 / 8)
Non-square
√ (2N − 1 = 17)
22 2 (Q10 )
√
⋆
1 + 20 √
3 ≈ 35.641016
√ (O11 )
24√ 3 (H12 / 12)
5 + 24
√ 3 (Q√13 , PG(2, 3))
24 3 + 2 26 (Q14 )
⋆ ∈ O(15, Q))
57 (O15
Belevitch obstructed (42 ̸= x2 + y 2 )

Best Explicit ∥O∥44
√
1 (H2 / 2)
11/9 ≈ 1.222222 [6]
1 (H4 /2)
29/25 = 1.160000† (G
√5 )
6/5 =√1.200000† (C6 / 5)
76−12 2
† (O ⋆ )
≈ 1.204682
7
49
√
1 (H8 / 8)
Open
10/9 √
≈ 1.111111 (C10 /3)
493−40 3
⋆ )
≈ 1.167267
(O11
363
√
1 (H12 / 12)
1.055834 (Q13 ) √
14/13 ≈ 1.076923 (C14 / 13)
⋆ )
57/50 = 1.140000 (O15
No C22 exists

ℓ1 = ℓ4 ?
Yes
Yes
Yes
Likely yes
No (strict)
Likely yes
Yes
Open
No (strict)
Open
Yes
Open
No (strict)
Open
Open

Theorem 6.1 (Universal N ≡ 2 (mod 4) ℓ1 -vs.-ℓ4 Bifurcation and Exact Riemannian Hessian
Rigidity).
(a) Universal N ≡ 2 (mod 4) bifurcation (N ≥ 6) and uniqueness at N = 6: For every
N = 2m ≡ 2 (mod 4) (m ≥ 3 odd) and every sign matrix S ∈ {±1}N ×N saturating the
Ehlich–Wojtas ceiling of Theorem 4.1 (S T S ∼ Mm ⊕ Mm ), its orthogonal polar factor
Q(S) ∈ O(N ) satisfies the universal strict ℓ4 lower bound
N
(23m2 − 28m + 8) − 8(2m − 1) (m − 1)(2m − 1)
≥
> 0,
N −1
m2 (2m − 1)2
p

∥Q(S)∥44 −

11

(17)


where (23m2 − 28m + 8)2 − 64(2m − 1)3 (m − 1) = m3 (17m − 8) > 0. Consequently, in
every dimension N ≡ 2 (mod 4) (N ≥ 6) admitting both an Ehlich–Wojtas matrix and a
symmetric conference matrix C
N ∈ {6, 10, 14}), no global ℓ1 -maximizer
√N (in particular
N
4
4
achieves ∥O∥4 ≤ N −1 = ∥CN / N − 1∥4 , and no conference matrix maximizes ∥O∥1 :

N = 10 :

√
√
√
∥Q6 ∥1 = 8 + 2 10 > 6 5 = ∥C6 / 5∥1 ,
√
√ 4
10
6
5∥4 ,
∥Q6 ∥44 = 401−40
>
=
∥C
/
6
225
5
√
∥Q10 ∥1 = 22 2 > 30 = ∥C10 /3∥1 ,

N = 14 :

4
29
∥Q10 ∥44 = 25
> 10
9 = ∥C10 /3∥4 ,
√
√
√
√
∥Q14 ∥1 = 24 3 + 2 26 > 14 13 = ∥C14 / 13∥1 ,

N =6:

√

78
∥Q14 ∥44 = 17369−936
≈ 1.099200 > 14
8281
13 ≈ 1.076923.

Moreover, at N = 6, Q6 is the unique global ℓ1 -maximizer in O(6) up to signed row and
column permutations.
(b) Exact positive-definite Riemannian Hessians of f (O) = ∥O∥44 on so(N ): Equipping
the tangent space TO O(N ) = so(N ) · O with the Frobenius inner product ⟨A, B⟩ = Tr(AT B)
(orthonormal basis Epq = √12 (epq −eqp ), 1 ≤ p < q ≤ N ), the Riemannian gradient vanishes
iff O◦3 OT ∈ Sym(N ), and the Hessian quadratic form is
Hess f (O)[A, A] = 12

N
X

2
Oij
(AO)2ij + 4

i,j=1

N
X

3
Oij
(A2 O)ij .

(18)

i,j=1

√
All three canonical non-Hadamard extremizers G5 ∈ O(5), C6 / 5 ∈ O(6), and O7⋆ ∈ O(7)
are critical points with strictly positive-definite Riemannian Hessians (hence isolated strict
local ℓ4 -minima up to signed permutations):
 [6]

[4]

56
4
• G5 ∈ O(5) (∥G5 ∥44 = 29
>0
25 , dim so(5) = 10): exact rational spectrum 5 , 25
4
56
(Tr = 344
),
satisfying
(H
−
I)(H
−
I)
=
0.
5
5
25
5
25
√ 4 6
√
 4 [5] 8 [10]
, 5
>0
• C6 / 5 ∈ O(6) (∥C6 / 5∥4 = 5 , dim so(6) = 15): rational spectrum 25
4
8
(trace 84
),
with
(H
−
I)(H
−
I)
=
0.
6
6
5
25
5
√
√
76−12 2
⋆
⋆
4
• O7 ∈ O(7) (∥O7 ∥4 =
, dim so(7) = 21): strictly positive definite over Q( 2)
49
√

2
with 21/21 positive exact LDLT pivots, trace 690+216
, and exact minimal poly49

nomial annihilating the three eigenvalues
{0.494147[6] , 0.608194[8] , 1.783612[7] }.

 3+15√2 [6]
49

,

√ 
17−6 2 [8]
,
14

√ 
4+6 2 [7]
7

≈

Proof. (a) Let N = 2m (m ≥ 3 odd) and let S = [A | B] ∈ {±1}N ×N satisfy S T S = Mm ⊕ Mm
(Mm = (N − 2)Im + 2Jm ). Setting α := (N − 2)−1/2 , β := (2N − 2)−1/2 , and c := (β − α)/m < 0,
−1/2
−1/2
−1/2
we have Mm
= αIm + cJm , so each entry of Q(S) = S(Mm ⊕ Mm ) in row i of the first
Pm
block equals αAij + cri , where ri := j=1 Aij ∈ {±1, ±3, . . . , ±m} is an odd integer. Since row
i
i
i of A has m+r
entries +1 and m−r
entries −1, its fourth-power contribution is
2
2
ϕ(ri2 ) :=

m + ri
m − ri
(α + cri )4 +
(−α + cri )4 = mα4 + (6mα2 c2 + 4α3 c)ri2 + c3 (mc + 4α)ri4 .
2
2

Because c < 0 and mc + 4α = β + 3α > 0, the coefficient c3 (mc + 4α) of (ri2 )2 is strictly negative,
so x 7→ ϕ(x) is strictly concave on [1, m2 ] and lies above its secant chord on [1, m2 ]:
ϕ(ri2 ) ≥ ϕ(1) +

ϕ(m2 ) − ϕ(1) 2
(ri − 1)
m2 − 1
12

(ri2 ∈ [1, m2 ]).


2
T T
T
Now N
i=1 ri = 1m A A1m = 1m Mm 1m = m(2N − 2) = N (N − 1), and identically for the
second block B. Summing the secant inequality over all N rows of A and B yields

P

ϕ(m2 ) − ϕ(1)
≥ 2N ϕ(1) +
(N − 2) .
m2 − 1
!

∥Q(S)∥44

1
1
Direct algebraic simplification using α2 = 2m−2
and β 2 = 4m−2
produces (17). Strict positivity
2
for every m ≥ 3 follows immediately from 23m − 28m + 8 > 0 and the exact polynomial identity
(23m2 − 28m + 8)2 − 64(2m − 1)3 (m − 1) = m3 (17m − 8) > 0.
TC
For any symmetric conference matrix √
CN ∈ {0, ±1}N ×N (CN
, N zeros
N = (N − 1)IN√
and N (N
1 = N N −1 <
√ − 1) entries
√ ±1), Qconf = CN / N√− 1 ∈ O(N ) satisfies
√ ∥Qconf ∥√
(N − 2) N − 2 + 2 2N − 2 (equivalently N N − 1 − (N − 2) N − 2 < 2 2N − 2, verified
by squaring) and ∥Qconf ∥44 = NN−1 . Explicit comparisons at N ∈ {6, 10, 14} verify:
√
√
√
= 6: (8 + 2 10)√2 − (6 5)2 = 32 10 − 76 > 0 (322 · 10 − 762 = 4464 > 0); and
• At N √
401−40 10
10
− 65 = 131−40
> 0 (1312 − 402 · 10 = 1161 > 0).
225
225
√
10
11
• At N = 10: (22 2)2 − 302 = 68 > 0, and 29
25 − 9 = 225 > 0 (with universal secant gap
11
2025 > 0).
√
√ 2
√ 2
√
3
+
2
26)
−
(14
13)
=
96
78 − 716 > 0 (962 · 78 − 7162 = 206,192 > 0),
• At N = 14: (24
√
√
8451−936 78
17369−936 78
14
− 13 =
> 0 (84512 − 9362 · 78 = 3,083,913 > 0).
and
8281
8281
√
To prove uniqueness at N = 6, let O ∈ O(6) attain ∥O∥1 = 8 √
+ 2 10 and set S := sgn(O) ∈
{±1}6×6 . By (2) and Theorem 4.1(b), S achieves ∥S∥∗ = 8 + 2 10, so S is nonsingular with
O = Q(S) = S(S T S)−1/2 (the unique maximizer of Tr(S T Q) over O(6)), and after signed column
permutations S = [A | B] (A, B ∈ {±1}6×3 ) satisfies AT A = B T B = M3 = 4I3 +2J3 and AT B =
0. Flipping row signs so every row of A has positive sum (∈ {1, 3}), let c0 , c1 , c2 , c3 ≥ 0 count
the rows equal to (1, 1, 1), (−1, 1, 1), (1, −1, 1), (1, 1, −1) respectively. Then c0 + c1 + c2 + c3 = 6
and (AT A)pq = 6 − 2(cp + cq ) = 2 for 1 ≤ p < q ≤ 3, forcing
cp+ cq = 2 and hence uniquely

J3 −2I3
c1 = c2 = c3 = 1, c0 = 3. Permuting rows puts A =
. Now any column v = ( wu )
J3

(u, w ∈ {±1}3 ) of B satisfies AT v = (J3 − 2I3 )u + J3 w = 0, i.e. 2uk = 1T u + 1T w for k = 1, 2, 3;
thus u = σ1 (σ ∈ {±1}) and 1T w = −σ. If two columns of B had opposite signs σp = −σq ,
then u(p) · u(q) = −3 and w(p) · w(q) ∈ {−3, 1}, yielding v (p) · v (q) ∈ {−6, −2} =
̸ 2. Therefore all
three columns of B share one sign σ (set σ = +1 by negating B, so B has top block J3 ), and
v (p) · v (q) = 3 + w(p) · w(q) = 2 forces w(p) · w(q) = −1, i.e. the three columns w(p) are the three
distinct vectors in {±1}3 of sum −1 (the columns of 2I3 − J3 ). Hence S is signed-permutation
equivalent to √
S6 , so O = Q(S) is signed-permutation equivalent to Q6 and necessarily has
401−40 10
4
∥O∥4 =
> 56 .
225

2
(b) Along the geodesic O(t) = etA O = I + tA + t2 A2 + O(t3 ) O (A ∈ so(N )), expanding
P
2
f (O(t)) = i,j (Oij + t(AO)ij + t2 (A2 O)ij )4 gives
f ′ (0) = 4 Tr (O◦3 OT )T A ,


f ′′ (0) = 12

X
i,j

2
Oij
(AO)2ij + 4

X

3
Oij
(A2 O)ij ,

i,j

yielding the criticality condition O◦3 OT ∈ Sym(N ) and (18). √
Direct exact rational evaluation of
the 10×10 matrix H5 for G5 and the 15×15 matrix H6 for C6 / 5 verifies (H5 − 45 I)(H5 − 56
25 I) = 0
4
8
with Tr(H5 ) = 344
(uniquely
determining
multiplicities
6
and
4)
and
(H
−
I)(H
−
I)
=
0 with
6 25
6 5
25
√
84
⋆
Tr(H6 ) = 5 (uniquely determining multiplicities 5 and 10, confirming [7]). For O7 ∈ O(7, Q( 2)),
√
exact LDLT factorization of the 21 × 21 Hessian matrix over Q( 2) yields 21/21 strictly positive
pivots.

13


Figure 2: (a) Exact (∥O∥44 , ∥O∥1 ) phase diagram
q on O(6) showing 1,500 Haar-random orthogonal
√
matrices, the Hölder lower bound ∥O∥1 ≥ 216/∥O∥44 (saturated exactly by C6 / 5), the
√
unconditional Ehlich–Wojtas ceiling 8 + 2 10, and the strict bifurcation between the unique
√
global ℓ1 -maximizer Q6 (1.2200, 14.3246) and the locally rigid conference ℓ4 -extremizer C6 / 5
4
(1.2000, 13.4164). (b) Landscape of exact
√ ℓ extremizer families across N = 2, . . . , 16, highlighting
the strict separation between CN / N − 1 and QN at N = 6, 10, 14 and the Hadamard-core
⋆ at N = 3, 7, 11, 15.
branch ON

7

Formal Lean 4.36.0 and Zero-Float Exact Verification

All algebraic, combinatorial, number-theoretic, and spectral claims in this manuscript are
backed by an open-source MIT five-layer verification suite archived at https://github.com/
lluiseriksson/barba-ehlich-wojtas-orthogonal-l1-l4-duality:
1. Layer 1 — AST-audited zero-float exact-Q and quadratic/biquadratic verifier
(verify_orthogonal_l1_l4_duality.py): 16/16 passing checks (C01–C16) with 0 float,
0 complex, and 0 ast.Div AST nodes, explicitly verifying: the Hermite quartic certificate
(C02); Barba mod-8 obstruction and N 2 gap (C03); exact N =√
3 jump closure and N = 5
Grover G5 (C04); exact N = 13 PG(2, 3) polar factor Q13 in Q( 3) (C05); universal Barba
sign preservation (C06); Ehlich–Wojtas
block identities
exact
√
√ and concavity gap (C07);
√ √
polar factors Q6 ∈ O(6, Q( 10)), Q10 ∈ O(10, Q( 2)), and Q14 ∈ O(14, Q( 3, 26))
(C08–C10); the Belevitch obstruction at N = 22 (C11); the universal Hadamard-core law
⋆ (C12–C13); the N = 6 bifurcation (C14); exact
and explicit matrices O7⋆ and rational O15
minimal polynomials of the
√ rational Hessians H5 and H6 (C15); and exact 21/21 positive
LDLT pivots of H7 in Q( 2) (C16).
2. Layer 2 — Standalone zero-import Lean 4.36.0 (lean/BarbaEhlichWojtasOrtho
gonal.lean): 33 constructive theorems compiled under -DwarningAsError=true and
audited via #print axioms, confirming 0 sorryAx and 0 Classical.choice. Covered
results span the Hermite four-factor identity and two-point collapse (t01–t05), Barba
sharpening, mod-8 obstruction, polar sign preservation, and N = 3, 5 exact closures (t06–
t11), Ehlich–Wojtas block moments, equal-split concavity, N 2 sharpening, the x2 + y 2 ̸= 42
proof for N = 22, and N = 6, 10 bifurcation gaps (t12–t18), Hadamard-core polar
orthogonality, Hermite–Zauner ℓ1 identity, sign preservation, and exact ℓ4 identities at N =
3, 7, 11, 15, 35 (t19–t26), and Hessian/comparison identities plus the universal m3 (17m − 8)
secant bifurcation identity (t27–t33).
3. Layer 3 — Adversarial pytest suite (tests/test_adversarial.py): 31 independent
14


Figure 3: (a) Strict bipartition concavity UB(a) − UB(N/2) in the Pinching–Hermite proof of
Theorem 4.1 for N = 6, 10, 14, peaking uniquely at a = b = N/2 with squared gap (a − b)2 .
(b) Exact positive-definite Riemannian Hessian spectra of f (O) = ∥O∥44 on so(N ) at G5 ∈ O(5)
√
[6]
[4]
4 [5] 8 [10]
({ 45 , 56
}),
C
/
5 ∈ O(6) ({ 25
, 5 }), and O7⋆ ∈ O(7) (21/21 strictly positive modes).
6
25
2

tests including exhaustive checks over all 2(N −1) normalized sign matrices for N ∈ {3, 4, 5}
(65,536 matrices at N = 5), all 64 orthogonal complements of S6 ’s first block, universal
secant-bound and Q14 /H7 exact checks, random Haar orthogonal and sign ensembles
up to N = 26, exact Sylvester Hadamard-core tests, numerical Hessian verification on
so(5), so(6), so(7), and 6-decimal Table 1 precision checks.
4. Layer 4 — Reproducible 300-DPI figure pipeline (scripts/generate_figures.py):
Deterministic generation of Figures 1–3.
5. Layer 5 — Typesetting and integrity build (paper/main.tex, MANIFEST.json):
Four-pass pdflatex+bibtex verified with zero warnings and zero overfull boxes.

8

Open Problems for the Research Community

Open Problem 8.1 (Exact global ℓ4 -minimizers on O(5), O(6), and O(7)). Riemannian
√ 6
Cayley optimization (80–120 restarts) and Theorem 6.1(b) establish G5 ( 29
25 ), C6 / 5 ( 5 ), and
√

2
O7⋆ ( 76−12
) as strictly rigid local ℓ4 -minima and overwhelming global candidates. Prove
49
6
unconditionally that L4 (5) = 29
25 , L4 (6) = 5 (resolving Open Problem 6.1 of [7]), and L4 (7) =
√
76−12 2
.
49

Open Problem 8.2 (Exact ν∗ (N ) and L1 (N ) for N ≡ 3 (mod 4) (N ≥ 7)). While Theorem 5.1(c) proves L1 (3) = ν∗ (3) = 5 via the +16 Gram
√ jump and greedy ascent over
{±1}7×7 (250 restarts) peaks unanimously at ∥K7 ∥∗ = 1 + 12 2, the single-entry +16 Frobenius
jump leaves a small gap to Barba’s ceiling at N ≥ 7 (18.229 vs. 17.971 at N = 7). Can
Ehlich’s N ≡ 3 (mod 4) block-Gram
decomposition [4] combined with Pinching–Hermite prove
√
L1 (N ) = ν∗ (N ) = 1 + (N − 1) N + 1 for N = 7 (and characterize the threshold dimension
where larger-block Gram matrices overtake KN )?
Open Problem 8.3 (Belevitch-obstructed ceiling at N = 22 and Ad(SU(4)) realizability of
⋆ ). Determine the exact sign nuclear ceiling ν (22) and orthogonal ceiling L (22) below the
O15
∗ √
1
√
arithmetically unreachable Ehlich–Wojtas value 20 20 + 2 42. Independently, for two-qubit
gates (N = 15), decide whether any orthogonal matrix in the Clifford-orbit or entry-modulus
15


⋆ ∈ O(15, Q) (∥O ⋆ ∥4 = 57 ) lies in the adjoint
class of the rational Hadamard-core polar matrix O15
15 4
50
image Ad(SU(4)) ⊂ SO(15), or prove a Lie-algebraic obstruction separating minU ∈SU(4) ∥RU ∥44
from 57
50 .

References
[1] Guido Barba. Intorno al teorema di Hadamard sui determinanti a valore massimo. Giornale
di Matematiche di Battaglini, 71:70–86, 1933.
[2] Vitold Belevitch. Theory of 2n-terminal networks with applications to conference telephony.
Electrical Communication, 27:231–244, 1950.
[3] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. SpringerVerlag, New York, 1997.
[4] Hartmut Ehlich. Determinantenabschätzungen für binäre Matrizen.
Zeitschrift, 83(2):123–132, 1964.

Mathematische

[5] Lluis Eriksson. Exact wigner–weyl ℓ4 -duality, universal hermite–zauner mana ceilings, prime
uniqueness of qutrit saturation, and rank-1 householder magic collapse. AIRR Preprint
ARR-2026-2B2QJ72AK18NBVZC, 2026.
[6] Lluis Eriksson. Hadamard-parity obstructions, exact quaternionic SO(3) ceilings, combinatorial weighing-matrix gates, and weingarten laws for unitary stabilizer magic. AIRR
Preprint ARR-2026-5S6KZQGD5183JVJ5, 2026.
[7] Lluis Eriksson. SU(4)/{±I} ∼
= SO(6) three-tier ℓ4 -Hadamard obstructions, all-n Clifford Schur–Weyl two-mode decay, and Gowers-U 3 diagonal no-go. AIRR Preprint
ARR-2026-5SAHXW64Q899ETTD, 2026.
[8] Jacques Hadamard. Résolution d’une question relative aux déterminants. Bulletin des
Sciences Mathématiques, 17:240–246, 1893.
[9] K. J. Horadam. Hadamard Matrices and Their Applications. Princeton University Press,
Princeton, NJ, 2007.
[10] John von Neumann. Some matrix-inequalities and metrization of matric-space. Tomsk
University Review, 1:286–300, 1937.
[11] Mieczysław Wojtas. On Hadamard’s inequality for the determinants of order non-divisible
by 4. Colloquium Mathematicum, 12(1):73–83, 1964.

16
