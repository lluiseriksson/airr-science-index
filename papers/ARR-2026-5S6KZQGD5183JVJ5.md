# Hadamard-Parity Obstructions, Exact Quaternionic SO(3) Ceilings, Combinatorial Weighing-Matrix Gates, and Weingarten Laws for Unitary Stabilizer Magic

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/](https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/ARR-2026-5S6KZQGD5183JVJ5-v1.pdf](https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/ARR-2026-5S6KZQGD5183JVJ5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5S6KZQGD5183JVJ5` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics
- **Keywords:** stabilizer Renyi entropy, unitary gate magic, Hadamard matrices, weighing matrices, quaternionic SO(3), Hadamard 2-designs, Makhlin invariants, Collins-Sniady Weingarten calculus, Clifford hierarchy, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.67/10 (7★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.25001278](https://doi.org/10.5281/zenodo.25001278) · **ARK:** [ark:/77985/a1arr20265s6kzqgd5183jvj5.v1](https://n2t.net/ark:/77985/a1arr20265s6kzqgd5183jvj5.v1)

## How to Cite

> Lluis Eriksson (2026). Hadamard-Parity Obstructions, Exact Quaternionic SO(3) Ceilings, Combinatorial Weighing-Matrix Gates, and Weingarten Laws for Unitary Stabilizer Magic. AIRR.SCIENCE, ARR-2026-5S6KZQGD5183JVJ5 (v1). https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/ https://doi.org/10.5281/zenodo.25001278

```bibtex
@article{arr_2026_5s6kzqgd5183jvj5,
  author  = {Lluis Eriksson},
  title   = {{Hadamard-Parity Obstructions, Exact Quaternionic SO(3) Ceilings, Combinatorial Weighing-Matrix Gates, and Weingarten Laws for Unitary Stabilizer Magic}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5S6KZQGD5183JVJ5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5S6KZQGD5183JVJ5/},
  doi     = {10.5281/zenodo.25001278},
}
```

## Abstract

We establish an exact algebraic and combinatorial theory of unitary gate magic measured by the 2-stabilizer Renyi entropy M_2(U) = -log_2 Xi_{d^2}(U) of the normalized Choi state (U tensor I)|Phi_d^+>, where Xi_{d^2}(U) = d^{-2}(1 + ||R_U||_4^4) and R_U is the (d^2-1)x(d^2-1) non-identity Pauli or Weyl-Heisenberg transfer matrix. For n-qubit gates (d = 2^n), R_U lies in SO(4^n-1) with order N = 4^n - 1 == 3 (mod 4), obstructing real Hadamard flatness ||R||_4^4 = 1. First, via a quaternionic S_4-symmetric polynomial identity ||O(q)||_4^4 = 3 - 16 e_2 + 64 e_2^2 - 96 e_3 + 768 e_4 and an explicit seven-square positive-integer decomposition on the ordered simplex cone, we prove unconditionally that min_{O in O(3)} ||O||_4^4 = 11/9 and max_{U in U(2)} M_2(U) = log_2(9/5), classifying all 96 SO(3) / 192 O(3) extremizers into the single Clifford double coset Cl_1 U_* Cl_1 of U_* = (X+Y+Z)/sqrt(3). Second, combining sign-matrix splitting, odd-parity and Mantel triangle-free Gram defects, and Mirsky's singular-value inequality, we prove an unconditional Theta(1/N) lower bound on min_{O in O(N)} ||O||_4^4 - 1 for every N != 0 (mod 4) (N >= 3), yielding a universal n-qubit gate-magic ceiling strictly below 2n - 1 for all n >= 1, matched at order Theta(1/N) by Hadamard 2-designs (4s^2-1, 2s^2-1, s^2-1), symmetric conference matrices, and finite projective planes PG(2,q). Third, we construct an explicit one-line two-qubit gate U_{15,9} = (2 sqrt(6))^{-1}(3 I x I + I x S + i S x (I - S)) in SU(4) whose scaled transfer matrix W_{15,9} = 3 R_{U_{15,9}} is an exact combinatorial weighing matrix W(15,9) achieving ||R_{U_{15,9}}||_4^4 = 5/3, Xi_{16}(U_{15,9}) = 1/6, and M_2(U_{15,9}) = log_2 6, establishing an unconditional superadditive entangling magic surplus of log_2(50/27) bits over all product two-qubit gates (extended to log_2(125/54) bits on three qubits via an exact chain gate achieving Xi_{64} = 2/27) together with an exact four-class Clifford-orbit Makhlin hierarchy {(0,1), (0,-1), (1/9,1/3), (-1/9,-1/3)} all sharing W(15,9). Fourth, we prove a sharp universal diagonal-gate barrier ||R_U||_4^4 >= 2(d-1) saturated by all canonical third-level Clifford-hierarchy diagonal gates (T, qutrit T_3, CS, and prime cubic phase U_3), an exact depth-2 cubic-QFT law ||R_{U_3 F_p U_3}||_4^4 = 3 - 4/p + 1/p^2 for all primes p >= 5, and exact Collins-Sniady Weingarten Haar laws exhibiting exact O(d^{-2}) cancellation: E[||R_U||_4^4] = 3 + 24/(d^2(d^2-9)) for n-qubit Paulis (d = 2^n >= 4) and 2 + 6/(d^2(d^2-4)) for odd-d Weyl-Heisenberg systems (d >= 3). All algebraic theorems are formally verified in standalone zero-import Lean 4.36.0 (32 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float exact-Q / cyclotomic suite.

## Full Text

AIRR.SCIENCE · ARR-2026-5S6KZQGD5183JVJ5 v1 [Quantum Information] 8 Dec 2026

Hadamard-Parity Obstructions, Exact Quaternionic
SO(3) Ceilings,
Combinatorial Weighing-Matrix Gates, and Weingarten
Laws
for Unitary Stabilizer Magic
Lluis Eriksson
Independent Researcher, Eriksson Lab
https://airr.science

December 8, 2026

Abstract
We establish an exact algebraic and combinatorial theory of unitary gate magic measured by
the 2-stabilizer Rényi entropy M2 (U ) = − log2 Ξd2 (U ) of the normalized Choi state (U ⊗ I)|Φ+
d ⟩,
where Ξd2 (U ) = d−2 (1 + ∥RU ∥44 ) and RU is the (d2 − 1) × (d2 − 1) non-identity Pauli or Weyl–
Heisenberg transfer matrix. For n-qubit gates (d = 2n ), RU ∈ SO(4n − 1) is real orthogonal
of order N = 4n − 1 ≡ 3 (mod 4), preventing saturation of the naive Cauchy–Schwarz floor
∥R∥44 ≥ 1 (which requires a real Hadamard matrix of order N ).
Our main results are fourfold. First, via a quaternionic S4 -symmetric polynomial identity
∥O(q)∥44 = 3 − 16e2 + 64e22 − 96e3 + 768e4 and an explicit seven-square positive-integer decomposition on the ordered simplex cone, we prove unconditionally that minO∈O(3) ∥O∥44 = 11
9
and maxU ∈U(2) M2 (U ) = log2 (9/5), classifying all global extremizers into the single Clifford
√
double coset Cl1 U⋆ Cl1 of the Hermitian magic reflection U⋆ = (X + Y + Z)/ 3. Second,
combining sign-matrix splitting, odd-parity and Mantel triangle-free Gram-matrix defects,
and Mirsky’s singular-value inequality, we prove an unconditional Θ(1/N ) lower bound on
minO∈O(N ) ∥O∥44 − 1 for every N ̸≡ 0 (mod 4) (N ≥ 3), yielding a universal n-qubit gate-magic
ceiling strictly below 2n − 1 for all n ≥ 1, matched at order Θ(1/N ) by explicit orthogonal
constructions from Hadamard 2-designs (4s2 − 1, 2s2 − 1, s2 − 1), symmetric conference matrices, and finite projective
planes PG(2, q). Third, we construct
an explicit one-line two-qubit
√

gate U15,9 = (2 6)−1 3I ⊗ I + I ⊗ S + iS ⊗ (I − S) ∈ SU(4) (S = X + Y + Z) whose
scaled transfer matrix W15,9 = 3RU15,9 is an exact combinatorial weighing matrix W (15, 9)
achieving ∥RU15,9 ∥44 = 53 , Ξ16 (U15,9 ) = 16 , and M2 (U15,9 ) = log2 6; this establishes an unconditional superadditive entangling magic surplus of log2 (50/27) ≈ +0.889 bits over all product
two-qubit gates (extended to log2 (125/54) ≈ +1.211 bits on three qubits via an exact chain
2
gate achieving Ξ64 = 27
) together with an exact four-class Clifford-orbit Makhlin hierarchy
1 1
{(0, 1), (0, −1), ( 9 , 3 ), (− 19 , − 13 )} all sharing W (15, 9). Fourth, we prove a sharp universal
diagonal-gate barrier ∥RU ∥44 ≥ 2(d − 1) saturated by all canonical third-level Clifford-hierarchy
diagonal gates (T , qutrit T3 , CS, and prime cubic phase U3 ), an exact depth-2 cubic–QFT law
∥RU3 Fp U3 ∥44 = 3 − 4/p + 1/p2 for all primes p ≥ 5, and exact Collins–Śniady
 Weingarten Haar
4
2 2
laws exhibiting exact O(d−2 ) cancellation:
E[∥R
∥
]
=
3
+
24/
d
(d
−
9)
for n-qubit Paulis
U
4

(d = 2n ≥ 4) and 2 + 6/ d2 (d2 − 4) for odd-d Weyl–Heisenberg systems (d ≥ 3). All algebraic
theorems are formally verified in standalone zero-import Lean 4.36.0 (32 theorems, zero sorry,
zero Classical.choice) and an AST-audited zero-float exact-Q and cyclotomic verification
suite.

1


1

Introduction

Non-stabilizerness, or quantum “magic,” is the essential resource separating universal fault-tolerant
quantum computation from classically simulable Clifford circuits [3, 18, 10]. Among operational magic monotones, the 2-stabilizer Rényi entropy (SRE) introduced by Leone, Oliviero,
and Hamma [13] and proven to be a genuine resource monotone in [12] stands out for its analytic
tractability, direct relation to Pauli moments, and experimental measurability. For a unitary gate
U ∈ U(d) acting on a d-dimensional Hilbert space (either n qubits with d = 2n and the Hermitian
Pauli basis, or a d-level qudit with the discrete Weyl–Heisenberg basis [9]), the gate’s stabilizer
magic is naturally quantified via its normalized Choi state |ΦU ⟩ = (U ⊗ I)|Φ+
d ⟩ [19, 13]:
1 + ∥RU ∥44
,
(1)
d2
where RU is the (d2 − 1) × (d2 − 1) non-identity transfer matrix with entries RU (P, Q) =
P
d−1 Tr(U P U † Q† ) and ∥RU ∥44 = P,Q̸=I |RU (P, Q)|4 .
Because RU is unitary (and real orthogonal RU ∈ SO(4n − 1) for n-qubit Pauli operators),
every row has unit ℓ2 -norm, so Cauchy–Schwarz yields the universal lower bound ∥RU ∥44 ≥ 1,
corresponding to the ceiling M2 (U ) ≤ log2 (d2 /2) (or 2n − 1 bits for n qubits). Equality ∥R∥44 = 1
holds if and only if R is completely flat, |Rij | = (d2 − 1)−1/2 for all i, j.
M2 (U ) := M2 (|ΦU ⟩) = − log2 Ξd2 (U ),

Ξd2 (U ) =

The central cross-domain collision. For every n-qubit system (n ≥ 1), the non-identity Pauli
transfer matrix RU lies in the real special orthogonal
) of dimension N = 4n − 1 ≡ 3
√ group SO(N
(mod 4). A completely flat real orthogonal matrix N O ∈ {±1}N ×N is a real Hadamard matrix,
which can exist only when N ∈ {1, 2} or 4 | N [17, 7]. Consequently, no n-qubit unitary gate can
ever saturate the Cauchy–Schwarz ceiling M2 (U ) = 2n − 1. This elementary arithmetic congruence
immediately links four seemingly distant subjects:
1. Quantum resource theory of gate magic: exact ceilings on M2 (U ), superadditive entangling
magic, and the optimality of third-level Clifford-hierarchy diagonal gates [8, 4];
2. Extremal ℓ4 -geometry on O(N ) and combinatorial design theory: how flat a real orthogonal
matrix of order N ̸≡ 0 (mod 4) can be, where exact extremizers recover Hadamard 2-designs,
symmetric conference matrices, projective planes PG(2, q), and Householder reflections [1, 7];
3. Combinatorial weighing matrices inside adjoint Lie groups: the realization of an exact 15 × 15
weighing matrix W (15, 9) ∈ {−1, 0, +1}15×15 inside Ad(SU(4)) ⊂ SO(15) via a one-line
two-qubit gate;
4. Weingarten random-matrix calculus: exact fourth-moment Haar averages EU ∼U(d) [∥RU ∥44 ] via
Collins–Śniady S4 character formulas [5, 6].
Summary of main results.
• Theorem 3.1 (Exact 1-qubit ceiling & SO(3) global ℓ4 -minimum): Using the exact
quaternionic S4 -symmetric law ∥O(q)∥44 = 3 − 16e2 + 64e22 − 96e3 + 768e4 and a constructive
seven-square positive-integer identity on the ordered simplex cone, we prove minO∈O(3) ∥O∥44 =
11
uniqueness up to the
9 and maxU ∈U(2) M2 (U ) = log2 (9/5) ≈ 0.8480 bits, with complete
√
single Clifford double coset Cl1 U⋆ Cl1 of U⋆ = (X + Y + Z)/ 3 (comprising three distinct
S4 -orbits of squared quaternion coordinates).
• Theorem 4.1 & Proposition 4.3 (Universal Hadamard-parity obstruction &
combinatorial-design hierarchy): For every N ̸≡ 0 (mod 4) (N ≥ 3) and every O ∈ O(N ),
we prove the unconditional lower bound
q
√
2
(
1
+
C
−
1
N odd,
1 − N1 ,
N
∥O∥44 ≥ 1 +
,
CN =

2
N
2 1 − N , N ≡ 2 (mod 4), N ≥ 6,
2


immediately tightening the n-qubit gate-magic ceiling for all n ≥ 1 (Corollary 4.2). Matching Θ(1/N ) upper bounds are proved explicitly via symmetric conference matrices ( NN−1 ),
2

−1)
Hadamard 2-designs (4s2 − 1, 2s2 − 1, s2 − 1) (1 + s2(2s
2 (2s+1)2 , rational at every n-qubit dimension
√

2
N = 4n − 1 via PG(2n − 1, 2)), and finite projective planes PG(2, q) (hitting exact 76−12
49
√

3
at N = 7 and 317−80
at N = 13).
169

weighing-matrix gate U15,9 &
• Theorem 5.1 & Proposition 5.3 (Exact 2-qubit √
superadditive surplus): The closed-form gate U15,9 = (2 6)−1 (3I ⊗I +I ⊗S+iS⊗(I −S)) ∈
SU(4) is local-unitary equivalent to a single CZ gate yet yields an exact weighing matrix
T
W15,9 = 3RU15,9 ∈ {−1, 0, +1}15×15 (W15,9 W15,9
= 9I15 , det(W15,9 /3) = +1, all-+1 diagonal)
5
1
4
with ∥RU15,9 ∥4 = 3 , Ξ16 (U15,9 ) = 6 , and M2 (U15,9 ) = log2 6 ≈ 2.5850 bits. Combined
with Theorem 3.1, this proves an unconditional superadditive entangling magic surplus of
log2 (50/27) ≈ +0.8890 bits over all product 2-qubit gates, extended to log2 (125/54) ≈ +1.2109
(3)
2
bits on 3 qubits by an exact chain gate Uchain with Ξ64 = 27
. We also prove an exact four-class
Clifford-orbit Makhlin hierarchy shifting (G1 , G2 ) across (0, 1), (0, −1), ( 19 , 31 ), and (− 19 , − 13 )
while preserving W (15, 9).
• Theorems 6.1, 6.2, and 6.3 (Diagonal barrier, depth-2 cubic–QFT, and Weingarten
laws): Every diagonal gate U ∈ U(d) satisfies ∥RU ∥44 ≥ 2(d − 1) (Ξd2 (U ) ≥ (2d − 1)/d2 ),
saturated exactly by all canonical level-3 Clifford-hierarchy diagonal gates: T (d = 2), qutrit
3
T3 = diag(1, ζ9 , ζ92 ) (d = 3), controlled-S (d = 4), and prime cubic phase U3 = diag(ωpx )
(p ≥ 5). Two cubic gates sandwiching a QFT achieve exact ∥RU3 Fp U3 ∥44 = 3−4/p+1/p2 (Ξp2 =
(2p − 1)2 /p4 ), jumping from O(1/p) to O(1/p2 ) magic scaling. Finally, exact Collins–Śniady
Weingarten integration yields E[∥RU ∥44 ] = 3 + 24/(d2 (d2 − 9)) (n-qubit Pauli, d = 2n ≥ 4;
9/5 at d = 2) and 2 + 6/(d2 (d2 − 4)) (odd-d WH, d ≥ 3), revealing exact cancellation of the
O(d−2 ) finite-size correction in both families.

2

Preliminaries and Symplectic Parseval Duality

Let H = Cd with d ≥ 2. We consider two standard unitary operator bases {Wα }α∈V indexed by a
finite abelian phase space V of order |V | = d2 :
1. n-qubit Pauli basis (d = 2n , V = F2n
2 ): Wα = P1 ⊗ · · · ⊗ Pn with Pj ∈ {I, X, Y, Z}, where
each Wα is Hermitian (Wα† = Wα ), unitary (Wα2 = I), and traceless for α ̸= 0, satisfying
Wα Wβ = (−1)⟨α,β⟩ Wβ Wα for the standard binary symplectic form ⟨·, ·⟩ on F2n
2 .
2. Qudit Weyl–Heisenberg basis (d ≥ 3, V = Z2d ): Wa,b = Xda Zdb , where (Xd |x⟩) =
⟨α,β⟩
|x + 1 mod d⟩ and (Zd |x⟩) = ωdx |x⟩ with ωd = e2πi/d , satisfying Wα Wβ = ωd Wβ Wα where
′
′
′
′
⟨(a, b), (a , b )⟩ = ba − ab mod d.
In both cases d1 Tr(Wα† Wβ ) = δα,β .
Definition 2.1 (Unitary transfer matrix and 2-stabilizer Rényi gate magic). For U ∈ U(d), the
non-identity transfer matrix RU of size N × N (N = d2 − 1) has entries
RU (α, β) :=


1 
Tr U Wα U † Wβ† ,
d

α, β ∈ V \ {0}.

(2)

The Choi stabilizer purity and 2-stabilizer Rényi gate magic are
Ξd2 (U ) :=

1 X
1 + ∥RU ∥44
4
T
⟨Φ
|(W
⊗
W
)|Φ
⟩
=
,
α
U
U
β
d2 α,β∈V
d2

+
−1/2
where |ΦU ⟩ = (U ⊗ I)|Φ+
d ⟩ with |Φd ⟩ = d

M2 (U ) := − log2 Ξd2 (U ),

P
4
4
α,β̸=0 |RU (α, β)| .
j=0 |j⟩|j⟩, and ∥RU ∥4 =

Pd−1

3

(3)


Using the Choi–Jamiołkowski identity ⟨ΦU |(Wα ⊗ WβT )|ΦU ⟩ = d−1 Tr(U † Wα U Wβ ) = RU † (α, β)
†
(for Hermitian Paulis, and up to the unit phase Wβ = ωdab W−β
and relabeling β 7→ −β in the
WH case, which leaves |RU † |4 unchanged), the terms with α = 0, β =
̸ 0 or α ̸= 0, β = 0 vanish
identically since U is unitary and Tr(Wα ) = 0 for α ̸= 0, while (α, β) = (0, 0) contributes 1. Because
Ad(U ) preserves the Hilbert–Schmidt inner product on the (d2 − 1)-dimensional traceless subspace,
RU ∈ U(d2 − 1) in general and RU ∈ SO(4n − 1) in the n-qubit Pauli case (since Ad(SU(2n )) is
connected and fixes the real subspace of traceless Hermitian matrices).

Lemma 2.2 (Clifford invariance, product multiplicativity, and Symplectic Parseval Duality).
Let U, U1 , U2 ∈ U(d) and let C1 , C2 ∈ Cl(d) be Clifford unitaries (normalizing the Pauli/Weyl–
Heisenberg group up to phases). Then:
(a) ∥RC1 U C2 ∥44 = ∥RU ∥44 and M2 (C1 U C2 ) = M2 (U ).
(b) Ξd2 d2 (U1 ⊗ U2 ) = Ξd2 (U1 ) Ξd2 (U2 ) and M2 (U1 ⊗ U2 ) = M2 (U1 ) + M2 (U2 ).
1 2

1

2

(c) Expanding U = α∈V cα Wα with pU (α) := |cα |2 = d−2 | Tr(U Wα† )|2 (
diagonal entries of RU equal the symplectic Fourier transform of pU :
P

RU (β, β) =

X

⟨α,β⟩

pU (α) ωd

α∈V pU (α) = 1), the

P

(∀β ∈ V \ {0}),

(4)

α∈V

where ωd = −1 in the n-qubit Pauli case, and therefore
1+

|RU (β, β)|2 = d2

X

X

pU (α)2 .

(5)

α∈V

β∈V \{0}

Proof. (a) Conjugation by a Clifford operator acts on {Wα }α̸=0 by a monomial unitary (signed
permutation for Paulis), which preserves the entrywise ℓ4 -norm of RU . (b) The full d21 d22 × d21 d22
transfer matrix of U1 ⊗U2 is (1⊕RU1 )⊗(1⊕RU2 ), whose entrywise ℓ4 -norm is (1+∥RU1 ∥44 )(1+∥RU2 ∥44 ).
P
P
(c) Substituting U = α cα Wα and U † = α′ cα′ Wα†′ into RU (β, β) = d−1 Tr(U Wβ U † Wβ† ) and
⟨α′ ,β⟩

commuting Wβ past Wα†′ via Wβ Wα†′ = ωd
RU (β, β) =

X

⟨α′ ,β⟩ 1

cα cα′ ωd

α,α′ ∈V

Wα†′ Wβ gives
d

Tr(Wα Wα†′ ) =

X

⟨α,β⟩

|cα |2 ωd

.

α∈V

Setting RU (0, 0) = 1 = α pU (α) and summing |RU (β, β)|2 over all β ∈ V yields (5) by orthogonality
P
⟨α−α′ ,β⟩
of symplectic characters β∈V ωd
= d2 δα,α′ .
P

3

Exact Quaternionic SO(3) Ceiling and 1-Qubit Gate Magic

For n = 1 qubit (d = 2, N = 3), the adjoint representation Ad : SU(2) → SO(3) is surjective with
kernel {±I}. Thus minimizing Ξ4 (U ) over all U ∈ U(2) is equivalent to minimizing ∥O∥44 over
all O ∈ O(3) (since ∥ − O∥44 = ∥O∥44 relates O(3) \ SO(3) to SO(3)). We now solve this global
non-convex optimization problem completely and constructively.
Theorem 3.1 (Exact SO(3) ℓ4 -minimum and 1-qubit gate-magic ceiling). Let O(q) ∈ SO(3) be the
rotation matrix associated with a unit quaternion q = (w, x, y, z) ∈ S 3 (w2 + x2 + y 2 + z 2 = 1), and
set (a, b, c, d) = (w2 , x2 , y 2 , z 2 ) ∈ ∆3 with elementary symmetric polynomials e1 = a + b + c + d = 1,
P
P
e2 = i<j ai aj , e3 = i<j<k ai aj ak , and e4 = abcd.
(a) Quaternionic S4 -symmetric law:
∥O(q)∥44 = 3 − 16e2 + 64e22 − 96e3 + 768e4 .
4

(6)


(b) Sharp global minimum: For every O ∈ O(3) and every U ∈ U(2),
11
∥O∥44 ≥ ,

5
Ξ4 (U ) ≥ ,
9

9

M2 (U ) ≤ log2

9
5

 

≈ 0.847997 bits.

(7)

(c) Complete classification of extremizers: Equality holds in (7) if and only if the unordered
quadruple {w2 , x2 , y 2 , z 2 } lies in one of the three S4 -orbits
n

o

n

0, 13 , 13 , 13 ,

o

n

0, 16 , 16 , 32 ,

1 1 1 3
12 , 12 , 12 , 4

o

.

Equivalently, O is signed-permutation equivalent (O = S1 RU⋆ S2 for independent signed
permutation matrices S1 , S2 ) to the π-rotation RU⋆ = 23 J3 − I3 (comprising 96 matrices in
SO(3) and 192 in O(3)), and U lies in the unique Clifford double coset Cl1 U⋆ Cl1 of the
Hermitian magic reflection
X +Y +Z
√
U⋆ :=
.
(8)
3
Proof. (a) In quaternion coordinates q = (w, x, y, z) ∈ S 3 , the rotation matrix is
w 2 + x2 − y 2 − z 2
2(xy − wz)
2(xz + wy)


w2 − x2 + y 2 − z 2
2(yz − wx)  .
O(q) =  2(xy + wz)
2(xz − wy)
2(yz + wx)
w2 − x2 − y 2 + z 2




Each symmetric off-diagonal pair cancels all odd powers of w, x, y, z:
4

2(xy − wz)

+ 2(xy + wz)

4

= 32 x4 y 4 + 6w2 x2 y 2 z 2 + w4 z 4 = 32(b2 c2 + 6abcd + a2 d2 ),


and analogously for the remaining two pairs. Combining these with the three diagonal fourth
powers (a + b − c − d)4 + (a − b + c − d)4 + (a − b − c + d)4 gives the fully S4 -symmetric polynomial
∥O(q)∥44 = 3

X

a4i − 4

X

a3i aj + 50

X

a2i a2j − 12

i<j

i̸=j

X

a2i aj ak + 648e4 .

i̸=j<k

Using the elementary symmetric expansions on s1 = e1 = 1,
e41 =

X

a4i + 4

e21 e2 =

X

a3i aj + 2

X

a2i a2j + 5

e22 =

X

a2i a2j + 2

X

a2i aj ak + 6e4 ,

X

a3i aj + 6

X

a2i a2j + 12

X

X

a2i aj ak + 24e4 ,

a2i aj ak + 12e4 ,
e1 e3 =

X

a2i aj ak + 4e4 ,

sequential elimination of a4i , a3i aj , a2i a2j , and a2i aj ak yields (6) identically.
(b) Homogenize F (a, b, c, d) := 3s41 − 16s21 e2 + 64e22 − 96s1 e3 + 768e4 where s1 = a + b + c + d.
By S4 -symmetry of F , we may assume without loss of generality that 0 ≤ a ≤ b ≤ c ≤ d, and
parameterize the ordered cone by nonnegative variables (a, u, v, w) ∈ R4≥0 via b = a+u, c = a+u+v,
d = a + u + v + w. Setting H := w − 8a − 5u − 2v, direct polynomial expansion verifies the exact
identity
P

P

P

P


9
F (a, a + u, a + u + v, a + u + v + w) − 11
s41
9
4
2
= 2w(w − 3u − 8a) − v(3u + w) − 32au − 24av + 20awH 2 + 16a2 H 2

+28au(8a − w)2 + 24av(8a − w)2 + 16v 2 (a − 2v)2 + v 2 (16a − 7w)2
+1600a2 u2 + 2176a2 uv + 48a2 v 2 + 972au3 + 1752au2 v + 88au2 w
+720auv 2 + 16auvw + 27u2 v 2 + 96uv 3 + 138uv 2 w + 128v 3 w + 10v 2 w2 .

5

(9)


Every term on the right-hand side of (9) is a nonnegative integer multiple of a square times a
monomial in a, u, v, w ≥ 0. Hence 9F (a, b, c, d) ≥ 11s41 on R4≥0 , proving ∥O(q)∥44 ≥ 11
9 for all
5
4
O ∈ O(3), and therefore Ξ4 (U ) = (1 + ∥RU ∥4 )/4 ≥ 9 .
(c) Suppose equality holds in (9) with a, u, v, w ≥ 0 and s1 = 4a + 3u + 2v + w > 0. Every term
on the right-hand side must vanish. From 48a2 v 2 = 0 we get av = 0, and from 16v 2 (a − 2v)2 = 0
we get v = 0 or a = 2v; in the latter case 2v 2 = av = 0, so in all cases v = 0. Next, 1600a2 u2 = 0
forces au = 0.
• If a = 0 and v = 0, the first square reduces to (2w(w − 3u))2 = 0, so either w = 0 (giving
(a, b, c, d) = (0, u, u, u), i.e. (0, 13 , 31 , 13 )) or w = 3u (giving (0, u, u, 4u), i.e. (0, 61 , 16 , 23 )).
• If u = 0 and v = 0, the first square and 16a2 H 2 = 0 force w = 8a (since a > 0 if w = 0 would
1 1 1 3
contradict 16a2 (−8a)2 = 0), giving (a, a, a, 9a), i.e. ( 12
, 12 , 12 , 4 ).
Evaluating O(q) on all three orbits shows that every minimizer has entries consisting of three entries
of magnitude 13 and six of magnitude 23 (one ± 31 per row and column), hence is signed-permutation
equivalent (O = S1 RU⋆ S2 ) to the π-rotation RU⋆ = 23 J3 − I3 (the negative of the Householder
reflection I3 − 23 J3 , with det RU⋆ = +1), yielding 96 minimizers in SO(3) and 192 in O(3) under
the left-right action of the 48-element octahedral group (whose orientation-preserving√subgroup of
order 24 is Ad(Cl1 )). Explicitly,
the three S4 -orbits correspond to U⋆ = (X + Y + Z)/ 3 (Orbit 1),
√
HU⋆ = (2I − iX + iZ)/ 6 (Orbit 2), and C3 U⋆ = exp(i π6 U⋆ ) (Orbit 3, where C3 = i exp(−i π3 U⋆ ) ∈
Cl1 cyclically permutes X → Y → Z, or up to global phase −i for exp(−i π3 U⋆ ) ∈ SU(2)).
Remark 3.2. Theorem 3.1 settles the exact hierarchy of 1-qubit gates: the canonical T -gate achieves
M2 (T ) = log2 (4/3) ≈ 0.4150 bits (Ξ4 = 3/4), a Haar-random 1-qubit gate averages E[Ξ4 ] = 7/10
(− log2 (7/10) ≈ 0.5146 bits; see Theorem 6.3), and the magic reflection U⋆ reaches the global
ceiling log2 (9/5) ≈ 0.8480 bits (Ξ4 = 5/9), strictly below the naive Cauchy–Schwarz ceiling 1 bit
by log2 (10/9) ≈ 0.1520 bits.

4

Universal Hadamard-Parity Obstruction and CombinatorialDesign Hierarchy

We now extend the N = 3 obstruction to every real orthogonal order N ̸≡ 0 (mod 4) (N ≥ 3),
proving the exact Θ(1/N ) scaling law of minO∈O(N ) ∥O∥44 − 1 with explicit non-asymptotic upper
and lower constants.
Theorem 4.1 (Universal Hadamard-parity obstruction on O(N )). Let N ≥ 3 satisfy N ̸≡ 0
(mod 4). Then for every real orthogonal matrix O ∈ O(N ),
q

∥O∥44 ≥ 1 +

1+

√

2

CN − 1

N

CN :=

,


1


1 − ,

N odd,

N

(10)



2

2 1 −
,

N ≡ 2 (mod 4), N ≥ 6.
N
√
√
In particular, lim inf N odd N (minO∈O(N ) ∥O∥44 − 1) ≥ ( 2 − 1)2 = 3 − 2 2 ≈ 0.17157, and
q
√
lim inf N ≡2 (mod 4) N (minO∈O(N ) ∥O∥44 − 1) ≥ ( 1 + 2 − 1)2 ≈ 0.30667.
Proof. Let ε := ∥O∥44 − 1 ≥ 0. Because every row of O has unit ℓ2 -norm,
PN
4
−1 , and summing over i = 1, . . . , N yields
j=1 Oij − N
ε=

N 
X

2
Oij
−

i,j=1

6

1
N

2

.

2
−1 )2 =
j=1 (Oij − N

PN

(11)


Define the sign matrix S ∈ {±1}N ×N by Sij = 1 if Oij ≥ 0 and Sij = −1 if Oij < 0, and
write ∆ := O − N −1/2 S. Since |Oij | + N −1/2 ≥ N −1/2 for all i, j, we have |Oij | − N −1/2 =
√
2 − N −1 |/(|O | + N −1/2 ) ≤
2 − N −1 |. Squaring and summing over all (i, j) gives
|Oij
N |Oij
ij
N 
X

∥∆∥2F =

i,j=1

1
|Oij | − √
N

2

≤N

N 
X

2
Oij
−

i,j=1

1
N

2

= N ε.

2

Next, lower-bound the Frobenius deviation N −1 SS T − IN F = N −2
Gram matrix SS T :

(12)

i̸=j (SS

P

T )2 of the sign
ij

• Case 1 (N odd): Every off-diagonal inner product (SS T )ij = N
k=1 Sik Sjk is a sum of N
T
terms in {±1}, hence is an odd integer, so |(SS )ij | ≥ 1 for all i ̸= j. Thus
P

2
N (N − 1)
1
1
≥
=1−
SS T − IN
= CN .
2
N
N
N
F

• Case 2 (N ≡ 2 (mod 4), N ≥ 6): Define the graph G on {1, . . . , N } whose edges are pairs
{i, j} with (SS T )ij = 0. For any three distinct rows i, j, k, let aij be the number of coordinates
where Sir =
̸ Sjr ; then (SS T )ij = N − 2aij . Since aij + ajk + aki is even (each coordinate
contributes 0 or 2 disagreements among three signs), we have
(SS T )ij + (SS T )jk + (SS T )ki = 3N − 2(aij + ajk + aki ) ≡ 3N ≡ 2

(mod 4).

Consequently, (SS T )ij , (SS T )jk , and (SS T )ki cannot all vanish, so G is triangle-free. By
Mantel’s theorem [15], |E(G)| ≤ ⌊N 2 /4⌋ = N 2 /4. Every non-edge {i, j} ∈
/ E(G) has a
nonzero even inner product (SS T )ij , hence |(SS T )ij | ≥ 2 and (SS T )2ij ≥ 4. Since there are at

least N2 − N 2 /4 = N (N − 2)/4 unordered non-edges (twice as many ordered pairs),
2
2·
1
SS T − IN
≥
N
F


N (N −2)
·4
2
4
=
2
1
−
= CN .
N2
N

Finally, let σ1 ≥ · · · ≥ σN ≥ 0 be the singular values of N −1/2 S. Because all singular values of
O ∈ O(N ) equal 1, Mirsky’s singular-value inequality [16, 2] yields
x2 :=

N
X

2
1
(σk − 1)2 ≤ √ S − O = ∥∆∥2F ≤ N ε.
N
F
k=1

(13)

In particular, |σk − 1| ≤ x for every k, so σk + 1 ≤ 2 + x. Therefore
CN ≤

N
N
2
X
X
2
1
SS T − IN
=
(σk2 − 1)2 =
(σk − 1)2 (σk + 1)2 ≤ (2 + x)2 x2 = (x + 1)2 − 1 .
N
F
k=1
k=1

Taking nonnegative square roots gives (x + 1)2 − 1 ≥
and combining with x2 ≤ N ε establishes (10).

√

CN , hence x ≥

q

1+

√

CN − 1. Squaring

Corollary 4.2 (Unconditional n-qubit unitary gate-magic ceiling). For every n ≥ 1 and every
n-qubit unitary gate U ∈ U(2n ), setting N = 4n − 1 ≡ 3 (mod 4),
2
Ξ4n (U ) ≥ n +
4

q

1+

√
2
1 − N −1 − 1
2
> n,
4n N
4

M2 (U ) < 2n − 1.

(14)

Proof. Since RU ∈ SO(4n − 1) and 4n − 1 ≡ 3 (mod 4) is odd for all n ≥ 1, Theorem 4.1 applies
directly to O = RU in (1).
7


We now show that the Θ(1/N ) scaling of Theorem 4.1 is sharp across both congruence classes
via four classical combinatorial design families.
Proposition 4.3 (Combinatorial-design ℓ4 -hierarchy on O(N )). (a) Symmetric conference
matrices (N ≡ 2 (mod 4)): Whenever a conference matrix CN ∈ {−1, 0, +1}N ×N of
T = (N − 1)I , e.g. Paley constructions N = pk + 1 ≡ 2 (mod 4) [17]),
order N exists (CN CN
N
−1/2
O = (N − 1)
CN ∈ O(N ) achieves
∥O∥44 =

N
1
=1+
.
N −1
N −1

(b) Hadamard 2-designs (N = 4s2 − 1): Let A ∈ {0, 1}N ×N be the incidence matrix of
a symmetric (4s2 − 1, 2s2 − 1, s2 − 1) Hadamard 2-design (which exists for every n-qubit
dimension N = 4n − 1 via the point-hyperplane design of PG(2n − 1, 2) with s = 2n−1 ∈ Z, as
well as Paley designs for prime N ≡ 3 (mod 4) [1]). Setting
O4s2 −1 := −

1
s+1
A+
(JN − A)
2s + 1
s(2s + 1)

(15)

yields an orthogonal matrix O4s2 −1 ∈ O(4s2 − 1) with exact ℓ4 -norm
∥O4s2 −1 ∥44 = 1 +

4s4 + 4s3 + 5s2 − 2
2(2s2 − 1)
=
.
s2 (2s + 1)2
s2 (2s + 1)2

(16)

In particular, for every n-qubit dimension N = 4n − 1 (s = 2n−1 ), O4n −1 has rational
57
679
9375
entries and rational ℓ4 -norm: 11
(N = 255),
9 (N = 3), 50 (N = 15), 648 (N = 63), 9248
√
4
−3/2
scaling as 1 + N + O(N
). For the Fano plane PG(2, 2) (N = 7, s = 2), (16) gives
√
76−12 2
≈ 1.204682.
49

(c) Projective planes PG(2, q) (N = q 2 + q + 1) and Householder reflections: For any
projective plane of order q with incidence
matrix A (parameters (q 2 + q + 1, q + 1, 1)), the

√
√
matrix O = β (−q + q)A + (JN − A) with β −2 = (q + 1)(q − q)2 + q 2 lies in O(q 2 + q + 1);
√

3
at q = 3 (N = 13) this gives ∥OPG(2,3) ∥44 = 317−80
≈ 1.055834. The Householder reflection
169
4

+16(N −1)
29
IN − N2 JN ∈ O(N ) gives (N −2) N
, yielding 11
3
9 (N = 3) and 25 = 1.16 (N = 5), and is
strictly beaten by conference matrices NN−1 for all N ≥ 6.

Proof. (a) Each of the N rows of CN has N − 1 entries of magnitude 1 and one 0, so ∥O∥44 =
N (N − 1)(N − 1)−2 = N/(N − 1). (b) Let v = 4s2 − 1, k = 2s2 − 1, λ = s2 − 1. Writing α = −s
and β = s + 1 before normalizing by s(2s + 1), the row squared norm is
kα2 + (v − k)β 2 = (2s2 − 1)s2 + 2s2 (s + 1)2 = s2 (4s2 + 4s + 1) = s2 (2s + 1)2 ,
and the inner product of any two distinct rows is
λα2 + 2(k − λ)αβ + (v − 2k + λ)β 2 = (s2 − 1)s2 − 2s2 · s(s + 1) + s2 (s + 1)2 = 0.
Hence O4s2 −1 ∈ O(4s2 − 1), and its ℓ4 -excess satisfies the exact polynomial identity
(4s2 − 1) (2s2 − 1)s4 + 2s2 (s + 1)4 − s4 (2s + 1)4 = 2s2 (2s2 − 1)(2s + 1)2 ,


dividing by s4 (2s + 1)4 gives (16). (c) For a symmetric (q 2 + q + 1, q + 1, 1) design, the off-diagonal
√
orthogonality
equation r2 + 2qr + (q 2 − q) = 0 has root r = −q + q, yielding exact orthogonality
√
3
and 317−80
at q = 3. Finally, setting N = m + 6 (m ≥ 0), ((N − 2)4 + 16(N − 1))(N − 1) − N 4 =
169
5
4
m + 20m + 152m3 + 536m2 + 832m + 384 > 0, proving NN−1 < ∥IN − N2 JN ∥44 for all N ≥ 6.
Remarkably, as Table 1 records, the exact combinatorial-design matrices match the unconstrained
Cayley–Riemannian numerical minima on O(N ) to machine precision at N = 3, 5, 6, 7, 10, 13, 14,
while at N = 11 and N = 15 non-two-valued orthogonal matrices achieve strictly lower norms
(1.1495 and 1.1101) than the corresponding Hadamard 2-designs.
8


Table 1: Exact ℓ4 -flatness hierarchy on O(N ) (N ̸≡ 0 (mod 4)): unconditional Mirsky–parity
lower bounds (Theorem 4.1), exact combinatorial-design upper bounds (Proposition 4.3), and
Cayley–Riemannian numerical minima on O(N ).
N

N mod 4

3
5
6
7
10
11
13
14
15
63
255

3
1
2
3
2
3
1
2
3
3
3

5

Exact design construction

Mirsky LB

Design ∥O∥44

Riemannian min

Householder / (3, 1, 0) (exact opt.)
Householder I5 − 25 J5
Paley conference C6
Fano plane PG(2, 2) (7, 3, 1)
Conference matrix C10
Paley (11, 5, 2) Hadamard 2-design
Projective plane PG(2, 3) (13, 4, 1)
Paley conference C14
PG(3, 2) (15, 7, 3) Hadamard 2-design
PG(5, 2) (63, 31, 15) (3-qubit)
PG(7, 2) (255, 127, 63) (4-qubit)

1.040316
1.028333
1.036487
1.021477
1.025499
1.014376
1.012325
1.019288
1.010783
1.002686
1.000671

11/9 ≈ 1.222222
29/25 = 1.160000
6/5
√= 1.200000
(76 − 12 2)/49 ≈ 1.204682
10/9
√ ≈ 1.111111
(493 − 40√3)/363 ≈ 1.167267
(317 − 80 3)/169 ≈ 1.055834
14/13 ≈ 1.076923
57/50 = 1.140000
679/648 ≈ 1.047840
9375/9248 ≈ 1.013733

1.222222
1.160000
1.200000
1.204682
1.111111
1.149526
1.055834
1.076923
1.110068
—
—

Exact Two-Qubit Weighing-Matrix Gate U15,9 and Superadditive
Magic

For n = 2 qubits (d = 4, N = 15), Theorem 3.1 and Lemma 2.2(b) immediately give the exact
product-gate ceiling: for all U1 , U2 ∈ U(2),
Ξ16 (U1 ⊗U2 ) = Ξ4 (U1 ) Ξ4 (U2 ) ≥

5
9

 2

=

25
,
81

M2 (U1 ⊗U2 ) ≤ log2


81
25


≈ 1.695994 bits. (17)

We now construct a remarkably simple closed-form two-qubit entangling gate that shatters this
product ceiling by realizing an exact combinatorial weighing matrix W (15, 9) [7] inside the adjoint
image Ad(SU(4)) ⊂ SO(15).
Theorem 5.1 (Exact
√ 2-qubit weighing-matrix gate U15,9 and superadditive magic surplus). Let
S := X + Y + Z = 3 U⋆ , and define the 4 × 4 matrix

1 
U15,9 := √ 3 I ⊗ I + I ⊗ S + i S ⊗ (I − S) .
2 6

(18)

Then:
(a) Unitarity and controlled magic-axis factorization: U15,9 ∈ SU(4) (det U15,9 = 1), and
up to global phase


π
π
U15,9 = exp i (U⋆ ⊗ I) − i (U⋆ ⊗ U⋆ ) ,
(19)
6
4
so U15,9 is local-unitary equivalent to a single CZ (or CNOT) gate, with Makhlin invariants
(G1 , G2 ) = (0, 1).
(b) Exact combinatorial weighing matrix W (15, 9): The scaled Pauli transfer matrix W15,9 :=
3RU15,9 has entries exclusively in {−1, 0, +1}, with exactly 9 nonzero entries in every row and
T
every column, W15,9 W15,9
= 9I15 , det(W15,9 /3) = +1, and constant diagonal (W15,9 )P P =
+1 for all 15 non-identity Paulis P . Moreover, U15,9 achieves exact symplectic Parseval
P
1
balance: pU15,9 (II) = 38 , pU15,9 (P ) = 24
(∀P =
̸ II), and 1 + P ̸=II RU15,9 (P, P )2 = 1 + 53 =
P
16 P pU15,9 (P )2 = 83 .
(c) Exact gate magic and unconditional superadditive entangling surplus:
5
∥RU15,9 ∥44 = ,
3

1
Ξ16 (U15,9 ) = ,
6
9

M2 (U15,9 ) = log2 6 ≈ 2.584963 bits,

(20)


Figure 1: (a) Exact SO(3) quaternionic ℓ4 -landscape ∥O(q)∥44 on the boundary simplex w = 0
(x2 + y 2 + z 2 = 1), displaying the global minimum 11/9 at Orbit 1 (0, 13 , 13 , 13 ) and the three
permutations of Orbit 2 (0, 16 , 16 , 32 ), alongside the T -gate edge value 2. (b) Universal ℓ4 -flatness gap
minO∈O(N ) ∥O∥44 − 1 for N = 3, . . . , 15: unconditional Mirsky–parity lower bounds (Theorem 4.1)
bracketed above by Hadamard 2-designs, symmetric conference matrices, Householder N = 5,
PG(2, 3) at N = 13, and Riemannian numerical search.
yielding an unconditional superadditive entangling magic surplus over all product 2-qubit
gates:
 
50
≈ +0.888969 bits.
(21)
M2 (U15,9 ) − max M2 (U1 ⊗ U2 ) = log2
27
U1 ,U2 ∈U(2)
(d) Four-class Clifford-orbit Makhlin hierarchy: Let Sph := diag(1, i) be the single-qubit
phase gate, so det(I ⊗ Sph ) = i2 = −1. Left-multiplying U15,9 by determinant-1 entangling
two-qubit Cliffords C ∈ Cl2 ∩ SU(4) preserves the weighing-matrix property W (15, 9) and
∥RCU15,9 ∥44 = 53 , yet splits the single Clifford double coset Cl2 U15,9 Cl2 across four distinct
local-unitary Cartan classes:
• C = I: CZ class, (G1 , G2 ) = (0, 1);
• C = (I ⊗ Sph ) SWAP: DCNOT class, (G1 , G2 ) = (0, −1);
• C = (I ⊗ Sph ) CNOT (equivalently (I ⊗ Sph ) CZ): non-Clifford XY class exp ic(XX +
√

Y Y ) with cos(2c) = 1/ 3 and (G1 , G2 ) = ( 19 , 13 );
• C
class exp i(c2 (XX +Y Y )− π4 ZZ) with cos(2c2 ) =
p = iSWAP: non-Clifford1 SWAP·XY
1
2/3 and (G1 , G2 ) = (− 9 , − 3 ).


Proof. (a) Since S † = S and S 2 = X 2 + Y 2 + Z 2 = 3I, the operators I ⊗ (3I + S) and S ⊗ (I − S)
are Hermitian and commute. Therefore
†
24 U15,9 U15,9
= I ⊗ (3I + S)2 + S 2 ⊗ (I − S)2

= I ⊗ (12I + 6S) + 3I ⊗ (4I − 2S) = 24 I ⊗ I.
√
On the +1 eigenspace P+ = 12 (I + U⋆ ) of the second qubit (S = + 3), U15,9 acts on the first qubit
as
√
√
 
 
π
3+ 3
3−3
π
π
√ I + i √ U⋆ = cos
I − i sin
U⋆ = e−i 12 U⋆ ,
12
12
2 6
2 6
10


√
while on the −1 eigenspace P− = 21 (I − U⋆ ) (S = − 3) it acts as
√
√
 
 
5π
3− 3
3+3
π
π
√ I + i √ U⋆ = sin
I + i cos
U⋆ = e+i 12 U⋆ .
12
12
2 6
2 6
π
π
π
π
π
Because − 12
= π6 − π4 and + 5π
12 = 6 + 4 , this coincides identically with exp(i 6 U⋆ ⊗ I − i 4 U⋆ ⊗ U⋆ ),
±iπ/12
±i5π/12
whose eigenvalues are e
,e
(product 1, so det U15,9 = 1). Rotating each qubit by
π
π
†
V ∈ SU(2) satisfying V U⋆ V = Z maps U15,9 to ei 6 Z⊗I e−i 4 Z⊗Z , which is local-unitary equivalent
to CZ = diag(1, 1, 1,√
−1) (whose Makhlin invariants [14, 11] are G1 = 0, G2 = 1).
(b) Write M = 2 6 U15,9 = 3I ⊗ I + I ⊗ S + iS ⊗ (I − S) ∈ M4 (Z[i]). Notice that pU15,9 (II) =
32 /24 = 3/8 and pU15,9 (P ) = 1/24 for all 15 non-identity Paulis P (since every non-identity Pauli
appears in M with coefficient ±1 or ±i). By Lemma 2.2(c), for every P ̸= II,

RU15,9 (P, P ) =

1 X
1
1
3
3
+
=+ ,
(−1)⟨Q,P ⟩ = −
8 24 Q̸=II
8 24
3

because Q∈P2 (−1)⟨Q,P ⟩ = 0 implies Q̸=II (−1)⟨Q,P ⟩ = −1. Thus every diagonal entry of W15,9 =
P
P
3RU15,9 equals +1, and P ̸=II RU15,9 (P, P )2 = 15/9 = 5/3 satisfies (5) with 16 P pU15,9 (P )2 =
9
15
16( 64
+ 576
) = 38 .
To determine all 225 entries of W15,9 analytically from (19), observe that S = X + Y + Z
is fixed by the single-qubit cyclic Clifford C3 : X 7→ Y 7→ Z 7→ X, so U15,9 commutes with the
9-element symmetry group ⟨C3 ⟩ × ⟨C3 ⟩. Under this action, the 15 non-identity Paulis split into
exactly three orbits, represented by I ⊗ X, X ⊗ I, and X ⊗ X. Decomposing X = √13 U⋆ + X⊥ with
X⊥ = 13 (2X − Y − Z) and Q⊥ := −iU⋆ X⊥ = √13 (Y − Z) (which anticommute with U⋆ and satisfy
iU⋆ Q⊥ = X⊥ ):
P

P

π

• For I ⊗ X: since I ⊗ X commutes with U⋆ ⊗ I, only e−i 4 U⋆ ⊗U⋆ acts, fixing I ⊗ U⋆ and sending
I ⊗ X⊥ 7→ −i(U⋆ ⊗ U⋆ )(I ⊗ X⊥ ) = U⋆ ⊗ Q⊥ , giving
†
U15,9 (I ⊗ X)U15,9
=


1
I ⊗ S + S ⊗ (Y − Z) ,
3

which has 3 + 3 · 2 = 9 entries in {± 13 } and 6 zeros.
π

π

• For X ⊗ I: first e−i 4 U⋆ ⊗U⋆ sends X⊥ ⊗ I 7→ Q⊥ ⊗ U⋆ ; then ei 6 U⋆ ⊗I rotates Q⊥ by + π3 around
U⋆ to cos π3 Q⊥ + sin π3 X⊥ = √13 (X − Z), giving
†
U15,9 (X ⊗ I)U15,9
=


1
S ⊗ I + (X − Z) ⊗ S ,
3

which again has 3 + 2 · 3 = 9 entries in {± 13 } and 6 zeros.
• For X ⊗ X: multiplying the two conjugated operators and using S 2 = 3I, (X − Z)S =
i(X − 2Y + Z), and S(Y − Z) = i(−2X + Y + Z) yields

1
I ⊗ (Y − Z) + (X − Z) ⊗ I
3

1
+ S ⊗ S − (X − 2Y + Z) ⊗ (−2X + Y + Z)
9
1
=
I ⊗ (Y − Z) + (X − Z) ⊗ I
3


†
U15,9 (X ⊗ X)U15,9
=

+ X ⊗ X + Y ⊗ (−X + Y + Z) + Z ⊗ X ,

which has 2 + 2 + 1 + 3 + 1 = 9 entries in {± 13 } and 6 zeros.
11


By ⟨C3 ⟩ × ⟨C3 ⟩ equivariance, every row (and, since W15,9 is orthogonal up to scale, every column) of
W15,9 = 3RU15,9 lies in {−1, 0, +1} with exactly 9 nonzero entries. Because RU15,9 ∈ Ad(SU(4)) ⊂
T
SO(15), both W15,9 W15,9
= 9I15 and det(W15,9 /3) = +1 hold automatically; the resulting 15 × 15
matrix is plotted in Figure 2(a).
(c) Since W15,9 has 15 × 9 = 135 entries in {±1} and 90 zeros, ∥RU15,9 ∥44 = 135/34 = 5/3, giving
Ξ16 (U15,9 ) = (1 + 5/3)/16 = 1/6 and M2 (U15,9 ) = log2 6. Subtracting the exact product ceiling (17)
gives log2 6 − log2 (81/25) = log2 (50/27).
(d) By Lemma 2.2(a), left-multiplying by any determinant-1 two-qubit Clifford C ∈ Cl2 ∩ SU(4)
preserves ∥RCU15,9 ∥44 = 53 and the W (15, 9) structure (by signed row permutation). Passing to the
Bell magic basis QB [14] and evaluating m = UBT UB in exact Gaussian integers for U = CU15,9
(det U = 1):
• For C = I, Tr(m) = 0 and Tr(m2 ) = −4, giving (G1 , G2 ) = (0, 1).
• For C = (I ⊗ Sph ) SWAP (det = (−1)(−1) = +1, same local-unitary class as eiπ/4 SWAP),
exact evaluation gives Tr(m) = 0 and Tr(m2 ) = 4, hence (G1 , G2 ) = (0, −1).
• For C = (I ⊗ Sph ) CNOT or (I ⊗ Sph ) CZ (det = +1, same local-unitary classes as eiπ/4 CNOT
and eiπ/4 CZ), exact evaluation yields Tr(m) = − 43 and Tr(m2 ) = 49 , hence G1 = Tr(m)2 /16 =
1
1
2
2
9 and G2 = (Tr(m) − Tr(m ))/4 = 3 . Comparing with the XY Cartan gate exp(ic(XX +
4
2
Y Y )), whose Makhlin invariants are
√ G1 = cos (2c) and G2 = 2 cos(4c) + 1 = 4 cos (2c) − 1,
matches identically at cos(2c) = 1/ 3.
4
2
• For C = iSWAP (det = +1), exact evaluation yields Tr(m) = − 4i
3 and Tr(m ) = − 9
1
iθ
−iθ
2
(spectrum {−i, −i, −ie , −ie } with cos θ = −1/3), hence G1 = (−4i/3) /16 = − 9 and
G2 = (−16/9 + 4/9)/4 = − 13 . Comparing with exp(i(c2 (XX + Y Y ) − π4 ZZ)), whose
invariants are G1 = − sin4 (2c2 ) andpG2 = 2 cos(4c2 ) − 1 = 1 − 4 sin2 (2c2 ), matches identically
at sin2 (2c2 ) = 1/3, i.e. cos(2c2 ) = 2/3.

Remark 5.2. In 80 independent random Cayley–Riemannian restarts on SU(4), 11 runs converged
to ∥RU ∥44 = 5/3 to 14 decimal places (1.66666666666667, realizing W (15, 9)), 69 stopped at a higher
local minimum (≈ 1.71293), and none went below 5/3. Notably, U15,9 beats the 2-qubit Haar
average E[∥RU ∥44 ] = 45/14 ≈ 3.2143 (Theorem 6.3) by nearly a factor of two (27/14 ≈ 1.929×), yet
remains separated from both the real orthogonal O(15) relaxation (≤ 1.1101) and the complex Z4
Weyl–Heisenberg minimum on the same Lie group SU(4) (≈ 1.3803), demonstrating an intrinsic
adjoint-representation gap (Open Problem 8.1).
The magic-axis construction (19) extends directly to multi-qubit graph interactions.
(j)

Proposition 5.3 (Exact 3-qubit magic-axis chain gate). On 3 qubits (d = 8, N = 63), let U⋆
denote U⋆ acting on qubit j ∈ {1, 2, 3}, and define
π (1)
π (1) (2)
(3) 
(2) (3) 
i U⋆ + U⋆ − i U⋆ U⋆ + U⋆ U⋆
∈ SU(8).
6
4


(3)
Uchain := exp
(3)

Then 6 Uchain ∈ M8 (Z[i]), its Pauli transfer matrix RU (3)

chain

{0, ± 19 , ± 29 , ± 13 , ± 94 }, and
∥RU (3) ∥44 =
chain

101
,
27

(3)

Ξ64 Uchain =


2
,
27

(3)

∈ SO(63) has entries exclusively in

M2 Uchain = log2

(3)


(22)


27
2


≈ 3.754888 bits.

(23)

Consequently, Uchain achieves an unconditional superadditive entangling magic surplus of
log2 (125/54) ≈ +1.210897 bits over all product 3-qubit gates (whose exact ceiling is 3 log2 (9/5) =
log2 (729/125)) and beats the canonical CCZ gate (Ξ64 (CCZ) = 11
32 , M2 = log2 (32/11) ≈ 1.5406
bits) by log2 (297/64) ≈ +2.2143 bits.
12


π

π

(j)

(k)

1
1
Proof. Using ei 6 U⋆ = 2√
(3I + iS) and e−i 4 U⋆ U⋆ = 3√
(3I − iS (j) S (k) ), the product of the
3
√ 2 √ 2 2
four commuting factors has denominator (2 3) (3 2) = 216 and numerator divisible by 36 in
(3)
M8 (Z[i]), reducing to M3 ∈ M8 (Z[i]) with M3 M3† = 36I8 (Uchain = 16 M3 ). Exact rational evaluation
1
of Rij = 288
Tr(M3 Pi M3† Pj ) over all 63 × 63 non-identity 3-qubit Paulis yields |Rij | ∈ {0, 19 , 29 , 13 , 49 },
101
128
2
4
∥R∥4 = 27 , and Ξ64 = (1 + 101
27 )/64 = 27·64 = 27 . Subtracting the exact product ceiling
3 log2 (9/5) = log2 (729/125) yields log2 (27/2) − log2 (729/125) = log2 (125/54), while comparing
with CCZ yields log2 (27/2) − log2 (32/11) = log2 (297/64).

Table 2: Exact multi-qubit unitary gate-magic hierarchy comparing diagonal benchmarks, exact
product ceilings U⋆⊗n , Collins–Śniady Haar benchmarks (reporting − log2 E[Ξ4n ] in the rightmost
column), explicit extremal gates, and Hadamard 2-design O(4n − 1) relaxations.
∥RU ∥44

Ξ4n (U )

M2 (U ) (bits)

Diagonal T (level-3 opt.)
Haar − log2 E[Ξ4 ]
Magic reflection U⋆ (exact max)
Naive Cauchy–Schwarz ceiling

2
9/5 = 1.800000
11/9 ≈ 1.222222
1

3/4 = 0.750000
7/10 = 0.700000
5/9 ≈ 0.555556
1/2 = 0.500000

0.415037
0.514573
0.847997
1.000000

n=2
(N = 15)

Diagonal CS (level-3 opt.)
Exact product ceiling U⋆⊗2
Haar − log2 E[Ξ16 ]
Weighing gate U15,9 (W (15, 9))
PG(3, 2) O(15) relaxation
Naive Cauchy–Schwarz ceiling

6
319/81 ≈ 3.938272
45/14 ≈ 3.214286
5/3 ≈ 1.666667
57/50 = 1.140000
1

7/16 = 0.437500
25/81 ≈ 0.308642
59/224 ≈ 0.263393
1/6 ≈ 0.166667
107/800 = 0.133750
1/8 = 0.125000

1.192645
1.695994
1.924712
2.584963
2.902389
3.000000

n=3
(N = 63)

Canonical CCZ gate
Diagonal barrier 2(d − 1)
Exact product ceiling U⋆⊗3
(3)
Magic-axis chain Uchain
Haar − log2 E[Ξ64 ]
PG(5, 2) O(63) relaxation
Naive Cauchy–Schwarz ceiling

21
14
7271/729 ≈ 9.973937
101/27 ≈ 3.740741
1323/440 ≈ 3.006818
679/648 ≈ 1.047840
1

11/32 = 0.343750
15/64 = 0.234375
125/729 ≈ 0.171468
2/27 ≈ 0.074074
1763/28160 ≈ 0.062607
1327/41472 ≈ 0.031997
1/32 = 0.031250

1.540568
2.093109
2.543991
3.754888
3.997543
4.965897
5.000000

Qubits n

Gate / Bound

n=1
(N = 3)

6

Universal Diagonal Barrier, Depth-2 Cubic–QFT, and Weingarten Laws

We now establish three exact theorems governing diagonal gates, structured qudit circuits, and
Haar-random unitaries across all dimensions d ≥ 2.
Theorem 6.1 (Sharp universal diagonal-gate magic barrier). Let U = diag(eiθ0 , . . . , eiθd−1 ) ∈ U(d)
be any diagonal unitary gate in dimension d ≥ 2 (with respect to either the n-qubit Pauli basis when
d = 2n or the Zd Weyl–Heisenberg basis for arbitrary d ≥ 2). Then
∥RU ∥44 ≥ 2(d − 1),

2d − 1
Ξd2 (U ) ≥
,
d2

!

M2 (U ) ≤ log2

d2
.
2d − 1

(24)

Moreover, (24) is sharp and saturated with equality by every canonical third-level Clifford-hierarchy
diagonal gate:
• d = 2 (1-qubit): the T -gate diag(1, eiπ/4 ) (∥RT ∥44 = 2, Ξ4 = 3/4);
• d = 3 (1-qutrit): the qutrit T -gate T3 = diag(1, ζ9 , ζ92 ) with ζ9 = e2πi/9 (∥RT3 ∥44 = 4,
Ξ9 = 5/9);
• d = 4 (2-qubit Pauli): the controlled-S gate CS = diag(1, 1, 1, i) (∥RCS ∥44 = 6, Ξ16 = 7/16);
13


Figure 2: (a) Exact 15 × 15 combinatorial weighing matrix W15,9 = 3RU15,9 ∈ {−1, 0, +1}15×15
realized by U15,9 ∈ SU(4), showing its 3-block cyclic symmetry, 9 nonzeros per row and column,
and all-+1 diagonal. (b) Multi-qubit gate-magic hierarchy M2 (U ) for n = 1, 2, 3 qubits highlighting
the exact superadditive entangling surpluses over the product ceiling U⋆⊗n .
3

• d = p ≥ 5 (all odd primes): the cubic phase gate U3 = diag(ωpx ) (∥RU3 ∥44 = 2(p − 1),
Ξp2 = (2p − 1)/p2 ).
Proof. Index the basis operators by (a, b) ∈ A × B where A = B = Fn2 (Pauli) or A = B = Zd
(Weyl–Heisenberg), so Wa,b = X a Z b with Z b diagonal. Because U is diagonal, it commutes with
every Z b : for a = 0 and b ̸= 0, U Z b U † = Z b , so RU ((0, b), (0, b′ )) = δb,b′ . These d − 1 operators
contribute exactly d − 1 to ∥RU ∥44 .
For each fixed a ̸= 0 and b ∈ B, the conjugated operator U X a Z b U † = X a Da Z b (where
′
Da = diag(ei(θx+a −θx ) ) is diagonal) lies strictly in the d-dimensional span of {X a Z b : b′ ∈ B}, so
RU ((a, b), (a′ , b′ )) = 0 whenever a′ ̸= a. Each row (a, b) therefore has at most d nonzero entries
whose squared moduli sum to 1. By Cauchy–Schwarz,
X

RU ((a, b), (a, b′ ))

b′ ∈B

4

≥

1
.
d

Summing over all d choices of b ∈ B and all d − 1 nonzero choices of a ∈ A \ {0} gives a second
contribution of at least (d − 1) · d · d−1 = d − 1. Adding the two blocks yields ∥RU ∥44 ≥ 2(d − 1)
and Ξd2 (U ) ≥ (1 + 2d − 2)/d2 = (2d − 1)/d2 .
Equality holds if and only if for every a ̸= 0, the discrete Fourier transform of the relative phase
vector va (x) = ei(θx+a −θx ) has constant modulus d−1/2 :
• For d = 2, T = diag(1, eiπ/4 ) gives v1 = (eiπ/4 , e−iπ/4
√ ), whose normalized Hadamard transform
is (cos π4 , i sin π4 ) = ( √12 , √i2 ), flat of modulus 1/ 2.
• For d = 3, T3 = diag(1, ζ9 , ζ92 ) has v1 = (ζ9 , ζ9 , ζ9−2 ). Using ζ93 = ω3 , its three transfer entries
satisfy 3|RT3 ((1, b), (1, b + k))|2 = 13 |ζ9 + ζ9 ω3k + ζ9−2 ω32k |2 = 13 |1 + ω3k + ω32k−1 |2 : for k = 0 this
is 13 |2 + ω32 |2 = 1, for k = 1 it is 13 |1 + 2ω3 |2 = 1, and for k = 2 it is 13 |2 + ω32 |2 = 1 (since
√
|2 + ω3 |2 = 4 − 2 + 1 = 3). Thus every entry has exact modulus |RT3 | = 1/ 3, and a = 2 is
conjugate to a = 1, giving ∥RT3 ∥44 = 4.
• For d = 4, CS = diag(1, 1, 1, i) has va ∈ {(1, 1, i, −i), (1, i, 1, −i), (i, 1, 1, −i)} (up to permutation) for the three nonzero a ∈ F22 ; every Walsh–Hadamard entry 14 (1 ± 1 ± i ∓ i) equals ± 12
or ± 2i of constant modulus 21 , giving ∥RCS ∥44 = 6.
14


3

• For any odd prime p ≥ 5, U3 = diag(ωpx ) gives (x + a)3 − x3 = 3ax2 + 3a2 x + a3 . Since p ∤ 3a
−1/2
for a ∈ F×
p , every Fourier entry is a normalized quadratic Gauss sum of exact modulus p
for all b′ ∈ Fp , giving ∥RU3 ∥44 = 2(p − 1).
While every diagonal gate is trapped at Ξd2 (U ) ≥ (2d − 1)/d2 = Θ(1/d), sandwiching a single
discrete Fourier transform Fp (Fjk = p−1/2 ωpjk ) between two cubic phase gates immediately collapses
Ξp2 to the optimal Θ(1/p2 ) scaling.
Theorem 6.2 (Exact depth-2 cubic–QFT gate-magic law). For every odd prime p ≥ 5, let
3
U3 = diag(ωpx ) and G2 := U3 Fp U3 ∈ U(p). Then
4
∥RG2 ∥44 = 3 − +
p

(2p − 1)2
Ξp2 (G2 ) =
,
p4

1
,
p2

!

M2 (G2 ) = 2 log2

p2
.
2p − 1

(25)

Proof. Since RG2 = RU3 RFp RU3 and Fp (Fjk = p−1/2 ωpjk ) is Clifford with Fp Xpa Zpb Fp† = ωp−ab Xp−b Zpa ,
its transfer matrix is RFp ((a, b), (a′ , b′ )) = ωp−ab δa′ ,−b δb′ ,a . Hence for any (a, b), (a′′ , b′′ ) ∈ F2p \{(0, 0)},
RG2 (a, b), (a′′ , b′′ ) =


X

′

RU3 (a, b), (a, b′ ) ωp−ab RU3 (−b′ , a), (a′′ , b′′ ) .


b′ ∈Fp

Because RU3 ((−b′ , a), (a′′ , b′′ )) = 0 unless b′ = −a′′ , at most one intermediate index b′ = −a′′
contributes, eliminating all cross-interference:
RG2 (a, b), (a′′ , b′′ )


= RU3 (a, b), (a, −a′′ ) · RU3 (a′′ , a), (a′′ , b′′ ) .


From the quadratic Gauss-sum modulus proved in Theorem 6.1, we partition (a, a′′ ) into three
disjoint blocks:
1. a ̸= 0 and a′′ =
̸ 0: (p − 1)2 p2 entries, each of exact modulus p−1/2 · p−1/2 = p−1 , contributing
(p − 1)2 p2 /p4 = (1 − 1/p)2 .
2. a = 0, b =
̸ 0: the first factor forces a′′ = −b ̸= 0 (modulus 1), and the second has modulus
p−1/2 for all p values of b′′ ; these (p − 1)p entries contribute (p − 1)p/p2 = 1 − 1/p.
3. a ̸= 0, a′′ = 0: the second factor forces b′′ = a (modulus 1), and the first has modulus p−1/2
for all p values of b; these (p − 1)p entries contribute 1 − 1/p.
Summing the three blocks gives ∥RG2 ∥44 = (1 − 1/p)2 + 2(1 − 1/p) = 3 − 4/p + 1/p2 , and Ξp2 (G2 ) =
(1 + 3 − 4/p + 1/p2 )/p2 = (4p2 − 4p + 1)/p4 = (2p − 1)2 /p4 .
Finally, we compute the exact Haar-random benchmark EU ∼U(d) [∥RU ∥44 ] for both n-qubit Pauli
and odd-d Weyl–Heisenberg transfer matrices, revealing a striking exact cancellation of the O(d−2 )
finite-size correction in both families.
Theorem 6.3 (Exact Collins–Śniady Weingarten Haar laws). Let U be drawn from the normalized
Haar measure on U(d).
(a) n-qubit Pauli transfer matrix (d = 2n ): For d = 2 (n = 1), E[∥RU ∥44 ] = 95 and
7
E[Ξ4 (U )] = 10
. For every d = 2n ≥ 4 (n ≥ 2),
3(d2 − 1)(d2 − 8)
24
=3+ 2 2
,
2
2
d (d − 9)
d (d − 9)
4(d4 − 9d2 + 6)
EU ∼U(d) [Ξd2 (U )] =
.
d4 (d2 − 9)
h

i

EU ∼U(d) ∥RU ∥44 =

15

(26)


(b) Odd-d Weyl–Heisenberg transfer matrix (d ≥ 3): For every odd d ≥ 3 (including d = 3),
6
2(d2 − 1)(d2 − 3)
=2+ 2 2
,
d2 (d2 − 4)
d (d − 4)
3(d4 − 4d2 + 2)
EU ∼U(d) [Ξd2 (U )] =
.
d4 (d2 − 4)
h

i

EU ∼U(d) ∥RU ∥44 =

(27)

Proof. By unitary invariance of the Haar measure, E[|RU (P, Q)|4 ] is independent of the choice of
non-identity basis elements P, Q (since every non-identity n-qubit Pauli is unitarily conjugate to
diag(Id/2 , −Id/2 ), and every non-identity odd-d WH operator of prime order—and in general any
Wα with Tr(Wαk ) = 0 for k = ±1, ±2, which holds for every α ̸= 0 when d ≥ 3 is odd—has identical
fourth-moment cycle traces). By the Collins–Śniady Weingarten formula [5, 6], for A1 = A2 = P ,
A3 = A4 = P † and B1 = B2 = Q† , B3 = B4 = Q,
E |RU (P, Q)|4 =


1 X
Wg(σ −1 τ, d) Trσ (A1 , A2 , A3 , A4 ) Trτ (B1 , B2 , B3 , B4 ),
d4 σ,τ ∈S

(28)

4

where Wg(π, d) = (4!)−2 λ⊢4, ℓ(λ)≤d (dim λ)2 sλ (1d )−1 χλ (π) sums over partitions λ of 4 with at
Q
Q
most d rows, and Trσ (A1 , . . . , A4 ) = c∈cyc(σ) Tr( i∈c Ai ).
Case (a) (Pauli, Ai = P , P 2 = I, Tr P = 0): A permutation σ ∈ S4 has Trσ =
̸ 0 if and
only if every cycle of σ has even length, leaving the 3 double transpositions (2, 2) (each with
Trσ = d2 ) and the 6 four-cycles (4) (each with Trσ = d). Evaluating the exact 9 × 9 quadratic form
P
d(d2 −1)(d+2)
d+3
−1
d
d
,
σ,τ Wg(σ τ, d) Trσ Trτ via the five S4 Schur dimensions s(4) (1 ) =
4 , s(3,1) (1 ) =
8
P

2

2

2

s(2,2) (1d ) = d (d12−1) , s(2,1,1) (1d ) = d(d −1)(d−2)
, and s(14 ) (1d ) = d4 :
8


• For d ≥ 4 (all five irreps active), the exact character sum simplifies to
E |RU (P, Q)|4 =


2

3(d2 − 8)
d2 (d2 − 1)(d2 − 9)

.

2

−8)
Multiplying by (d2 − 1)2 gives 3(dd2−1)(d
= 3 + d2 (d242 −9) via (d2 − 1)(d2 − 8) = d2 (d2 − 9) + 8.
(d2 −9)

• For d = 2, only the three irreps with ℓ(λ) ≤ 2 contributeR ((4), (3, 1), (2, 2)), yielding
1 4 dt
E[|RU (P, Q)|4 ] = 15 (matching the uniform S 2 fourth moment −1
t 2 = 15 ) and E[∥RU ∥44 ] =
9/5, E[Ξ4 ] = 7/10.
Case (b) (Odd-d WH, d ≥ 3): Because d is odd and d ≥ 3, a cycle c of length ≤ 4 has
Q
Tr( i∈c Ai ) = d if and only if its net exponent (#{0, 1} ∩ c) − (#{2, 3} ∩ c) equals 0 (otherwise it is
±1 or ±2, neither divisible by odd d ≥ 3). The active permutations are the 2 double transpositions
pairing {0, 1} with {2, 3} (each with Trσ = d2 ) and all 3! = 6 four-cycles in S4 (each containing all
four indices {0, 1, 2, 3} with net exponent (+1) + (+1) + (−1) + (−1) = 0, hence Trσ = d since P
and P † commute), for 2 + 6 = 8 active permutations in total. Summing (28) over these 8 × 8 = 64
2 −3)
pairs for ℓ(λ) ≤ 4 gives E[|RU (P, Q)|4 ] = d2 (d2(d
2 −1)(d2 −4) . At d = 3 (truncating to ℓ(λ) ≤ 3, i.e.
2

3

−29d+6)
omitting (14 )), the exact formula yields E[∥RU ∥44 ] = (d −1)(11d
, which evaluates at d = 3
6d3 (d2 −4)
2(9−1)(9−3)
8·216
2
2
to 6·27·5
= 32
= 32
15 , coinciding identically with
15 . Multiplying by (d − 1) and applying
9(9−4)
(d2 − 1)(d2 − 3) = d2 (d2 − 4) + 3 yields (27) for every odd d ≥ 3.

7

Formal Verification and Reproducibility

To guarantee zero floating-point illusions and complete independent reproducibility, every algebraic
theorem, matrix identity, and rational table entry in this paper is independently certified across
three layers in the public MIT-licensed companion repository (https://github.com/lluiserikss
on/unitary-gate-magic-hadamard-weighing):
16


Table 3: Exact comparison of diagonal barriers (Theorem 6.1), depth-2 cubic–QFT gates (Theorem 6.2), Weingarten Haar averages (Theorem 6.3), and extremal unitary transfer norms across
dimensions d = 2, 3, 4, 5, 7, 8, 11.
d

Basis

2
3
4
5
7
8
11

Pauli (N = 3)
WH (N = 8)
Pauli (N = 15)
WH (N = 24)
WH (N = 48)
Pauli (N = 63)
WH (N = 120)

Diagonal opt. 2(d − 1)

Depth-2 U3 Fp U3

Haar E[∥RU ∥44 ]

Explicit / best unitary ∥RU ∥44

2 (T )
4 (T3 )
6 (CS)
8 (U3 )
12 (U3 )
14
20 (U3 )

—
—
—
56/25 = 2.2400
120/49 ≈ 2.4490
—
320/121 ≈ 2.6446

9/5 = 1.8000
32/15 ≈ 2.1333
45/14 ≈ 3.2143
352/175 ≈ 2.0114
1472/735 ≈ 2.0027
1323/440 ≈ 3.0068
9440/4719 ≈ 2.0004

11/9 ≈ 1.2222 (U⋆ , exact)
≈ 1.2266 (Riemannian)
5/3 ≈ 1.6667 (U15,9 )
≈ 1.4268 (Riemannian)
—
(3)
101/27 ≈ 3.7407 (Uchain )
—

Figure 3: (a) Transfer-matrix ℓ4 -norm ∥RU ∥44 across dimension d: universal diagonal barrier 2(d − 1)
saturated by level-3 Clifford-hierarchy gates (T , T3 , CS, U3 ), exact Pauli and Weyl–Heisenberg
Weingarten Haar curves, depth-2 cubic–QFT gates 3 − 4/p + 1/p2 , exact extremal Pauli gates (U⋆ ,
U15,9 ), and Riemannian WH minima. (b) Log-log decay of the finite-size Weingarten excess above
the Gaussian limits (3 for Pauli, 2 for WH), demonstrating exact O(d−2 ) cancellation and pure
O(d−4 ) scaling (24d−4 and 6d−4 ) in contrast to the O(d−2 ) Hadamard-parity gap of PG(2n − 1, 2)
orthogonal matrices.
1. Standalone zero-import Lean 4.36.0 formalization: The module lean/UnitaryGateMa
gicHadamard.lean compiles cleanly under lean -DwarningAsError=true with 32 machinechecked theorems covering the quaternionic S4 -identity, the seven-square positive-integer SOS
decomposition (9), the unconditional global SO(3) lower bound 11/9 and complete three-orbit
zero classification, the Hadamard 2-design orthogonality and ℓ4 -gap identities, the Mantel
N ≡ 2 (mod 4) defect, conference vs. Householder dominance, the exact 15 × 15 weighing
matrix W15,9 and its superadditive magic surplus, the 3-qubit chain gate surplus, the depth-2
cubic–QFT identity, and the Weingarten O(d−2 )-cancellation identities. Exhaustive #print
axioms audits across all 32 theorems confirm zero sorryAx and zero Classical.choice.
2. AST-audited zero-float exact-Q, Q(i), and cyclotomic Z[ζm ] verification suite: The
standalone script verify_unitary_gate_magic.py parses its own AST to assert zero floatingpoint/complex literals and zero floating-point division (ast.Div) operators, then executes 16
exact checks (C01–C16) verifying all matrix constructions, W15,9 exact determinant +1, the
four-class Makhlin hierarchy {(0, 1), (0, −1), (1/9, 1/3), (−1/9, −1/3)}, qutrit T3 in Z[ζ9 ], full
17


24×24 depth-2 cubic–QFT in Z[ζ5 ], exact Collins–Śniady S4 Weingarten formulas, and rational
Mirsky–parity brackets, outputting a deterministic SHA-256 certificate in MANIFEST.json.
3. Adversarial test suite and reproducible STIX figures: The suite tests/test_adv
ersarial.py stress-tests random SO(3), O(N ), diagonal gates, prime cubic–QFT circuits,
exponential factorizations, and Haar Monte Carlo moments against all proven bounds, while
figures/generate_figures.py regenerates all three 300-DPI STIX figures deterministically.

8

Open Problems

Our results expose three sharp structural frontiers connecting unitary Lie groups, combinatorial
designs, and quantum resource theory:
Open Problem 8.1 (Global optimality of the 2-qubit weighing-matrix gate U15,9 ). Prove or refute
Pauli2 4
that minU ∈SU(4) ∥RU
∥4 = 53 (equivalently, maxU ∈U(4) M2 (U ) = log2 6), achieved uniquely up to
the two-qubit Clifford double coset Cl2 U15,9 Cl2 . More generally, for which n ≥ 3 does the adjoint
image Ad(SU(2n )) ⊂ SO(4n − 1) contain an exact combinatorial weighing matrix W (4n − 1, w)?
Open Problem 8.2 (Adjoint Lie-group realizability gap at Hadamard dimensions). For odd
prime √
d ≥ 3, the order N = d2 − 1 is divisible by 8, so real Hadamard matrices HN ∈ O(N ) with
∥HN / N ∥44 = 1 exist (e.g. H8 for the qutrit d = 3). Yet numerical Riemannian optimization
over U(d) yields strictly larger values (≈ 1.22664 at d = 3, 1.42678 at d = 5, 1.49320 at d = 6).
WHd 4
Prove an unconditional algebraic lower bound minU ∈U(d) ∥RU
∥4 > 1 for all d ≥ 3 (exploiting the
preservation of associative multiplication or Lie structure constants in Ad(SU(d))), and determine
lim inf d→∞ minU ∈U(d) ∥RU ∥44 .
Open Problem 8.3 (Sharp asymptotic ℓ4 -flatness constants on O(N )). Determine the exact
asymptotic constants
codd := lim inf N
N odd


min ∥O∥44 − 1 ,

O∈O(N )

c2 mod 4 :=

lim inf

N ≡2

(mod 4)

N


min ∥O∥44 − 1 .

O∈O(N )

√
Theorem 4.1 and q
Proposition 4.3 prove 3 − 2 2 ≤ codd ≤ 4 (with empirical O(15) suggesting
√
codd ≤ 1.66) and ( 1 + 2 − 1)2 ≤ c2 mod 4 ≤ 1; in particular, is NN−1 the exact global minimum
on O(N ) whenever a symmetric conference matrix CN exists, and what replaces it at non-existence
orders such as N = 22?

References
[1] Thomas Beth, Dieter Jungnickel, and Hanfried Lenz. Design Theory, volume 1. Cambridge
University Press, Cambridge, 2nd edition, 1999.
[2] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. Springer,
New York, 1997.
[3] Sergey Bravyi and Alexei Kitaev. Universal quantum computation with ideal Clifford gates
and noisy ancillas. Physical Review A, 71(2):022316, 2005.
[4] Earl T. Campbell, Hussain Anwar, and Dan E. Browne. Magic-state distillation in all prime
dimensions using quantum Reed-Muller codes. Physical Review X, 2(4):041021, 2012.
[5] Benoît Collins. Moments and cumulants of polynomial random variables on unitary groups,
the Itzykson-Zuber integral, and free probability. International Mathematics Research Notices,
2003(17):953–982, 2003.

18


[6] Benoît Collins and Piotr Śniady. Integration with respect to the Haar measure on unitary,
orthogonal and symplectic group. Communications in Mathematical Physics, 264(3):773–795,
2006.
[7] Anthony V. Geramita and Jennifer Seberry. Orthogonal Designs: Quadratic Forms and
Hadamard Matrices, volume 45 of Lecture Notes in Pure and Applied Mathematics. Marcel
Dekker, New York, 1979.
[8] Daniel Gottesman and Isaac L. Chuang. Demonstrating the viability of universal quantum
computation using teleportation and single-qubit operations. Nature, 402:390–393, 1999.
[9] David Gross. Hudson’s theorem for finite-dimensional quantum systems. Journal of Mathematical Physics, 47(12):122107, 2006.
[10] Mark Howard and Earl Campbell. Application of a resource theory for magic states to
fault-tolerant quantum computing. Physical Review Letters, 118(9):090501, 2017.
[11] Barbara Kraus and J. Ignacio Cirac. Optimal creation of entanglement using a two-qubit gate.
Physical Review A, 63(6):062309, 2001.
[12] Lorenzo Leone and Lennart Bittel. Stabilizer entropies are monotones for magic-state resource
theory. Physical Review A, 110(4):L040403, 2024.
[13] Lorenzo Leone, Salvatore F. E. Oliviero, and Alioscia Hamma. Stabilizer Rényi entropy.
Physical Review Letters, 128(5):050402, 2022.
[14] Yuriy Makhlin. Nonlocal properties of two-qubit gates and mixed states, and the optimization
of quantum computations. Quantum Information Processing, 1(4):243–252, 2002.
[15] Willem Mantel. Problem 28. Wiskundige Opgaven, 10:60–61, 1907.
[16] Leon Mirsky. Symmetric gauge functions and unitarily invariant norms. Quarterly Journal of
Mathematics, 11(1):50–59, 1960.
[17] Raymond E. A. C. Paley. On orthogonal matrices. Journal of Mathematics and Physics,
12(1–4):311–320, 1933.
[18] Victor Veitch, Seyed Ali Hamed Mousavian, Daniel Gottesman, and Joseph Emerson. The
resource theory of stabilizer quantum computation. New Journal of Physics, 16(1):013009,
2014.
[19] Xin Wang, Mark M. Wilde, and Yuan Su. Quantifying the magic of quantum channels. New
Journal of Physics, 21(10):103002, 2019.

19
