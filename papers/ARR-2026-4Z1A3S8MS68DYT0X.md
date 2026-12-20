# A Sharp Boundedness Phase Transition for Controlled Gates in the Clifford Hierarchy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/](https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/ARR-2026-4Z1A3S8MS68DYT0X-v1.pdf](https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/ARR-2026-4Z1A3S8MS68DYT0X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4Z1A3S8MS68DYT0X` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Quantum computation, Group theory, Number theory
- **Keywords:** Clifford hierarchy, controlled quantum gates, Pauli periodicity, phase transition, semi-Clifford gates, Sylow 2-subgroups, Pascal matrix, cyclotomic norms, divided-power ring, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.72/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264z1a3s8ms68dyt0x.v1](https://n2t.net/ark:/77985/a1arr20264z1a3s8ms68dyt0x.v1)

## How to Cite

> Lluis Eriksson (2026). A Sharp Boundedness Phase Transition for Controlled Gates in the Clifford Hierarchy. AIRR.SCIENCE, ARR-2026-4Z1A3S8MS68DYT0X (v1). https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/

```bibtex
@article{arr_2026_4z1a3s8ms68dyt0x,
  author  = {Lluis Eriksson},
  title   = {{A Sharp Boundedness Phase Transition for Controlled Gates in the Clifford Hierarchy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4Z1A3S8MS68DYT0X (v1)},
  url     = {https://airr.science/papers/ARR-2026-4Z1A3S8MS68DYT0X/},
}
```

## Abstract

Controlled gates play a central role in fault-tolerant quantum compilation, magic-state distillation, and the algebraic classification of the Clifford hierarchy C_k(n). Xu and Wang (arXiv:2602.22201, Open Problem 1; QIQCOP op-e432fc5ff73e63be) asked for the maximum finite Clifford-hierarchy level L(n, k, m) of the controlled unitary CU = |0><0| x I_n + |1><1| x U over all n-qubit gates U in C_k(n) of Pauli periodicity m(U) = m such that CU in C_infinity(n+1), whether L(n, k, m) stays bounded independently of n for fixed (k, m), and whether controlled versions of the He-Robitaille-Tan (HRT26) third-level permutation gates remain in C_infinity with unbounded level or exit C_infinity entirely. We resolve the boundedness question completely by establishing a sharp phase transition across all (k, m), determine L(n, k, m) exactly throughout the bounded regime (modulo the k = 2 upper bound of Xu and Wang) and on one qubit, establish minimal two-qubit separation, and settle the HRT26 dichotomy unconditionally via five tightly coupled theorems: (1) Universal m <= 1 collapse: L(n, k, 0) = 2 and L(n, k, 1) = k + 1 for every n >= 1 and k >= 2, proved via a coupled descending-commutator induction covering all non-generator Paulis and attained on one qubit by W_k = diag(e^{-i pi/2^k}, e^{i pi/2^k}) X; (2) Unbounded semi-Clifford jump for all k >= 3, m >= 2: via the characteristic-2 Pascal-Dihedral factorization J_r = M_r N_r ((N_r)_{i,j} = binom(i,j) mod 2, M_r = 1 + N_{r-1}) of the single Jordan block of multiplicative order 2^{ceil(log_2 r)}, we construct explicit semi-Clifford classical permutations U_r in C_3(2r+1) \ C_2(2r+1) with fixed Pauli periodicity m(U_r) = 2, CU_r in C_infinity(2r+2) certified by explicit Clifford interleaving into the Sylow 2-subgroup G_{2r+2}, and ell_{2r+2}(CU_r) >= ceil(log_2 r) + 3 -> infinity, lifted via a control-phase stability lemma to all k >= 3 and m >= 2; (3) Sharp boundedness phase transition: modulo Xu-Wang's k = 2 upper bound, sup_n L(n, k, m) < infinity iff k = 2 or m <= 1; (4) Exact single-qubit ceiling L(1, k, m) = max(k + 1, m + 2) for all k >= 2, m >= 1 via an elementary cyclotomic norm obstruction, versus minimal two-qubit separation via V_k = e^{-i pi/2^k} SWAP(Z_k x X) achieving ell_3(CV_k) = k + 2 > L(1, k, 2) for all k >= 3; and (5) Sylow 2-subgroup hierarchy theorem Z_r(H) <= C_{r+2}(n) for finite 2-groups H >= P_n, control closure of staircase Toffoli networks, and gate-for-gate identification of the HRT26 gate U_r^{HRT} (Proposition 5.2 of arXiv:2510.04993) with the inverse of the divided-square map pi_r(u) = u + gamma_2(u) in F_2[t_1,...,t_r]/(t_i^2), proving C(U_r^{HRT}) in C_infinity(2^r) unconditionally with ell_{2^r}(C(U_r^{HRT})) >= r + 3. Backed by 87 public pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 native_decide), an AST=(0,0,0) zero-float verification suite, an 85-digit mpmath.iv interval audit, and 7/7 pytest -W error tests on MIT release v1.0.0 (https://github.com/lluiseriksson/clifford-controlled-jump-transition).

## Full Text

AIRR.SCIENCE · ARR-2026-4Z1A3S8MS68DYT0X v1 [Quantum information] 16 Dec 2026

A Sharp Boundedness Phase Transition for Controlled
Gates
in the Clifford Hierarchy
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
Controlled gates play a central role in fault-tolerant quantum compilation, magic-state
distillation, and the algebraic classification of the Clifford hierarchy Ck (n). Xu and Wang
(arXiv:2602.22201, Open Problem 1; QIQCOP op-e432fc5ff73e63be) asked for the maximum finite Clifford-hierarchy level L(n, k, m) of the controlled unitary CU = |0⟩⟨0| ⊗ In +
|1⟩⟨1| ⊗ U over all n-qubit gates U ∈ Ck (n) of Pauli periodicity m(U ) = m such that
CU ∈ C∞ (n + 1), whether L(n, k, m) stays bounded independently of n for fixed (k, m), and
whether controlled versions of the He–Robitaille–Tan (HRT26) third-level permutation gates
remain in C∞ with unbounded level or exit C∞ entirely. We resolve the boundedness question
completely by establishing a sharp phase transition across all (k, m), determine L(n, k, m)
exactly throughout the entire bounded regime and on one qubit, establish minimal two-qubit
separation, and settle the HRT26 dichotomy unconditionally via five tightly coupled theorems:
1. Universal m ≤ 1 collapse (Theorem 1.1): L(n, k, 0) = 2 and L(n, k, 1) = k + 1 for every
n ≥ 1 and every k ≥ 2. The upper bound is proved via a coupled descending-commutator
induction on k covering all non-generator Paulis in Pn+1 , and attainment is realized
k
k
already on one qubit by Wk = diag(e−iπ/2 , eiπ/2 )X ⊗ In−1 .
2. Unbounded semi-Clifford jump for every k ≥ 3 and m ≥ 2 (Theorem 1.2): Using the
exact characteristic-2 Pascal–Dihedral factorization Jr =
 Mr Nr of the single Jordan
block of multiplicative order 2⌈log2 r⌉ (where (Nr )i,j = ji mod 2 and Mr = 1 ⊕ Nr−1 ),
we construct explicit semi-Clifford classical permutations Ur ∈ C3 (2r + 1) \ C2 (2r + 1)
with m(Ur ) = 2, CUr ∈ C∞ (2r + 2) (certified by an explicit Clifford interleaving into
the lower-triangular Sylow 2-subgroup G2r+2 ), and ℓ2r+2 (CUr ) ≥ ⌈log2 r⌉ + 3 → ∞. A
control-phase stability lemma lifts this unbounded family to every k ≥ 3 and m ≥ 2.
3. Sharp boundedness phase transition (Theorem 1.3): Modulo the k = 2 upper bound of
Xu and Wang [10], supn≥1 L(n, k, m) < ∞ holds if and only if k = 2 or m ≤ 1.
4. Exact single-qubit ceiling versus minimal two-qubit separation (Theorem 1.4): On
one qubit, an elementary cyclotomic norm obstruction yields L(1, k, m) = max(k +
1, m + 2) for all k ≥ 2 and m ≥ 1. Already on two qubits, the explicit gate Vek =
k
e−iπ/2 SWAP(Zk ⊗ X) ∈ Ck (2) satisfies m(Vek ) = 2 and ℓ3 (C Vek ) = k + 2 > L(1, k, 2)
for every k ≥ 3.
5. Sylow 2-subgroup hierarchy theorem and exact HRT26 resolution (Theorem 1.5): Every
finite 2-group H ≤ U (2n ) containing Pn lies inside C∞ (n) via its upper central series
(Zr (H) ⊆ Cr+2 (n)). In particular, every staircase-form Toffoli network (for a fixed qubit
ordering in which each gate’s controls precede its target) lies in Gn , so its controlled
extension belongs to C∞ (n + 1). Identifying the HRT26 gate UrHRT of Proposition 5.2
of [8] with the inverse of the divided-square map πr (u) = u + γ2 (u) in F2 [t1 , . . . , tr ]/(t2i )
yields C(UrHRT ) ∈ C∞ (2r ) unconditionally with ℓ2r (C(UrHRT )) ≥ r + 3, settling the open
HRT26 dichotomy.

1


The recursive induction skeletons (conditional on an axiomatized controlled-extension interface
ControlledExt), universal finite-field Pascal–Dihedral factorization, true upper central series
inclusion, and Sylow 2-subgroup lower-triangularity proofs (87 public theorems) are checked
in Lean 4.36.0 pure-Init with zero Mathlib, zero sorry, zero Classical.choice, and zero
native_decide, complemented by a zero-float exact algebraic verification suite (AST=(0,0,0))
and an 85-digit interval-arithmetic audit.

Contents
1 Introduction
1.1 Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Structure of the Paper . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
6

2 Preliminaries and Foundational Lemmas
2.1 The Discrete Clifford Hierarchy and Controlled Operators . . . . . . . . . . . . .
2.2 Block-Diagonal Lemma, Padding Invariance, Periodicity Bound, and ControlPhase Stability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

6
6

3 Universal m ≤ 1 Collapse: Proof of Theorem 1.1

9

4 Unbounded Semi-Clifford Jump: Proofs of Theorems 1.2 and 1.3
4.1 The Characteristic-2 Pascal–Dihedral Factorization . . . . . . . . . . . . . . . . .
4.2 Explicit Interleaving and Proof of Theorems 1.2 and 1.3 . . . . . . . . . . . . . .

11
11
12

5 Single-Qubit Ceiling and Two-Qubit Separation: Proof of Theorem 1.4
5.1 The Cyclotomic Norm Obstruction on One Qubit . . . . . . . . . . . . . . . . . .
5.2 Proof of Theorem 1.4 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

14
14
14

7

6 Sylow 2-Subgroup Hierarchy Theorem and HRT26 Resolution: Proof of
Theorem 1.5
17
6.1 Finite 2-Groups Containing Pn Inside C∞ (n) . . . . . . . . . . . . . . . . . . . . 17
6.2 Exact Identification with HRT26 and Proof of Theorem 1.5(b) . . . . . . . . . . 17
7 Formal Verification, Exact Computation, and Open Directions
7.1 Tier 1: Lean 4.36.0 Pure-Init Formalization (87 Public Theorems) . . . . . . . .
7.2 Tier 2 & Tier 3: Zero-Float Exact Algebra and 85-Digit Interval Audit . . . . . .
7.3 Scope and Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

1

19
19
20
21

Introduction

The Clifford hierarchy {Ck (n)}k≥1 , introduced by Gottesman and Chuang [1] to classify gates
teleportable using stabilizer resources, sits at the structural core of fault-tolerant quantum
computation. Whereas the first level C1 (n) = Pn (the n-qubit discrete Pauli group) and the
second level C2 (n) (the Clifford group) are well-understood finite groups modulo global phase,
higher levels Ck (n) (k ≥ 3) are no longer groups [2], exhibit subtle non-semi-Clifford structure
beginning at n = 3 qubits [2, 3], and resist complete structural classification [4, 5, 6, 7, 9, 11].
One of the most basic circuit primitives is adding a single control qubit: given an n-qubit
unitary U ∈ U (2n ), form the (n + 1)-qubit controlled unitary
!

CU := |0⟩⟨0| ⊗ In + |1⟩⟨1| ⊗ U =

2

In 0
.
0 U

(1)


For diagonal gates D ∈ Ck (n), controlling shifts the Clifford-hierarchy level by at most one:
CD ∈ Ck+1 (n + 1) [4]. For general Clifford targets U ∈ C2 (n), however, the level of CU can
m
jump arbitrarily high as a function of the Pauli periodicity m(U ) := min{m ≥ 0 : U 2 ∈
Pn }. Specifically, Xu and Wang [10] recently proved that for every Clifford gate U ∈ C2 (n)
with m(U ) < ∞ and U ∈
/ {±In }, the controlled gate CU lies in C∞ (n + 1) with exact level
ℓn+1 (CU ) = m(U ) + 2 whenever m(U ) ≥ 1 (and ℓn+1 (CU ) ≤ 2 when m(U ) = 0). In their
Open Problem 1, catalogued in the Quantum Information and Quantum Computation Open
Problems (QIQCOP) Zoo as op-e432fc5ff73e63be [12], Xu and Wang asked what happens for
higher-level targets U ∈ Ck (n) (k ≥ 3):
For n ≥ 1, k ≥ 2, and m ≥ 0, determine the maximum finite level
n

o

L(n, k, m) := max ℓn+1 (CU ) : U ∈ Ck (n), m(U ) = m, CU ∈ C∞ (n + 1) , (2)
and in particular determine whether L(n, k, m) stays bounded independently of n
for fixed (k, m), as well as whether controlled versions of the He–Robitaille–Tan [8]
third-level permutation gates whose inverses have unbounded hierarchy level remain
in C∞ with unbounded level or exit C∞ entirely.
(For every fixed (n, k, m) with k ≥ 2 and m ≥ 0, the maximum in (2) is well-defined and
m+1
finite: U = eiπ/2
In witnesses nonemptiness, while Ck (n)/U (1) is finite by induction on k,
since U ∈ Ck (n) is determined up to global phase by the map P 7→ U P U † on the finite group Pn
and (U P U † )2 = P 2 = ±I pins each image to finitely many phases in Ck−1 (n); fixing m(U ) = m
then leaves only finitely many admissible global phases.)
Because U ∈ C2 (n) already satisfies L(n, 2, m) = m + 2 for every m ≥ 1 (independent of n),
a natural question was whether for higher levels k ≥ 3 the controlled level ℓn+1 (CU ) remains
bounded by a function of (k, m) alone, such as k + m or max(k + 1, m + 2). Two further
phenomena frame the problem: first, Anderson and Weippert [7] proved that CU ∈ C∞ (n + 1)
requires U ∈ C∞ (n) and m(U ) < ∞, while de Silva and Lautsch [11] constructed a five-qubit
gate U ∈ C5 (5) with m(U ) = 3 and U † ∈
/ C∞ (5) (hence CU ∈
/ C∞ (6)), demonstrating that
hierarchy membership and finite Pauli periodicity do not in general suffice for CU ∈ C∞ (n + 1).
Second, He, Robitaille, and Tan [8] constructed third-level permutation gates UrHRT ∈ C3 (2r − 1)
whose inverses satisfy (UrHRT )−1 ∈
/ Cr (2r − 1), raising the dichotomy in [12] of whether C(UrHRT )
exits C∞ (2r ) or stays in C∞ (2r ) with level diverging in r. Moreover, as noted in [12], the Pauli
periodicity m(UrHRT ) grows with r (m(U3HRT ) = m(U4HRT ) = 2 but m(U6HRT ) ≥ 3), so even
settling the HRT26 dichotomy cannot by itself resolve whether L(n, 3, m) diverges at fixed m.

1.1

Main Results

We resolve the boundedness question of QIQCOP op-e432fc5ff73e63be completely by establishing a sharp boundedness phase transition precisely at the boundary (k = 2 or m ≤ 1) versus
(k ≥ 3 and m ≥ 2), determine L(n, k, m) exactly across the entire bounded regime and on one
qubit, prove along the way that m(U ) ≤ 1 does suffice unconditionally for CU ∈ Ck+1 (n + 1)
(contrasting with m = 3 in [11]), construct a new semi-Clifford family with fixed m = 2 whose
controlled levels diverge in n, and settle the HRT26 dichotomy unconditionally (while leaving
the exact asymptotic growth rate of L(n, k, m) for fixed k ≥ 3, m ≥ 2, n ≥ 2 as explicit open
problems in Section 7). Table 1 summarizes the boundedness phase diagram and exact bounds
established across Theorems 1.1–1.5.
Let us state the five main theorems precisely.
Theorem 1.1 (Universal m ≤ 1 Exact Formula). For every n ≥ 1 and every k ≥ 2:
(a) L(n, k, 0) = 2.
3


Table 1: Boundedness phase diagram and exact bounds for L(n, k, m) across (n, k, m) with
k ≥ 2, m ≥ 0.
Regime

Exact value / lower bound

Bounded in n? Result

m = 0, n ≥ 1, k ≥ 2
m = 1, n ≥ 1, k ≥ 2
k = 2, m ≥ 1, n ≥ 1
n = 1, k ≥ 2, m ≥ 1
n = 2, k ≥ 3, m = 2
k ≥ 3, m ≥ 2, n = 2r + 1
HRT26, n = 2r − 1

L(n, k, 0) = 2
L(n, k, 1) = k + 1
L(n, 2, m) = m + 2
L(1, k, m) = max(k + 1, m + 2)
L(2, k, 2) ≥ k + 2 > L(1, k, 2)
L(2r + 1, k, m) ≥ max(⌈log2 r⌉ + 3, m + 2)
C(UrHRT ) ∈ C∞ (2r ), ℓ ≥ r + 3

Yes
Yes
Yes
(n = 1 fixed)
Jump at n = 2
No (→ ∞)
No (→ ∞)

Thm. 1.1(a)
Thm. 1.1(b)–(c)
[10], Prop. 2.3
Thm. 1.4(a)
Thm. 1.4(b)
Thms. 1.2, 1.3
Thm. 1.5(b)

(b) Every unitary U ∈ Ck (n) satisfying U 2 ∈ Pn automatically satisfies CU ∈ Ck+1 (n + 1).
Consequently, L(n, k, 1) ≤ k + 1.
k

k

(c) The single-qubit involution Wk := diag(e−iπ/2 , eiπ/2 )X ∈ Ck (1) padded as Wk ⊗ In−1
satisfies (Wk ⊗ In−1 )2 = I2n , m(Wk ⊗ In−1 ) = 1, ℓn (Wk ⊗ In−1 ) = k, and ℓn+1 (C(Wk ⊗
In−1 )) = k + 1. Hence
L(n, k, 1) = k + 1

for all n ≥ 1, k ≥ 2.

The heart of Theorem 1.1(b) is a coupled induction on k (the Descending-Commutator
Conjugation Lemma, Lemma 3.1) establishing simultaneously that Ω(P † C) ∈ Ck (n + 1) and
C(P † C) ∈ Ck+1 (n + 1) for all C ∈ Ck (n) with C 2 ∈ {±I} and all P ∈ Pn . Because Ck is not a
group for k ≥ 3, verifying membership in Ck+1 (n + 1) requires checking conjugation against every
Pauli P0 ⊗ Q ∈ Pn+1 (P0 ∈ {I, Z, X, Y }, arbitrary Q ∈ Pn ), not merely single-qubit generators.
Remarkably, the uniform bound of Theorem 1.1 breaks down the instant both k ≥ 3 and
m ≥ 2, even within the restricted subclass of semi-Clifford classical permutation gates.
Theorem 1.2 (Explicit Unbounded Semi-Clifford Family for All k ≥ 3, m ≥ 2). For every
integer r ≥ 3, let n = 2r + 1 and s := ⌈log2 r⌉ ≥ 2. Let Nr ∈ GL(r, F2 ) be the lower-unitriangular
Pascal matrix (Nr )i,j = ji mod 2 (0 ≤ i, j < r), and let Mr := 1 ⊕ Nr−1 ∈ GL(r, F2 ). Define
the (2r + 1)-qubit classical permutation unitary on registers (c, R1 , R2 ) ∈ F2 × Fr2 × Fr2 by
Ur := SWAPR1 ↔R2 ·Cc (Mr ⊗ Mr ) · (Ic ⊗ IR1 ⊗ Nr ).

(3)

Then:
(a) Mr2 = Nr2 = Ir , Mr =
̸ Ir , and Mr Nr = Jr := Ir + Sr , the single r × r Jordan block over F2
of exact multiplicative order 2s = 2⌈log2 r⌉ .
(b) Ur is semi-Clifford with ℓ2r+1 (Ur ) = 3, Ur4 = I, Ur2 = (Ic ⊗ Nr ⊗ Nr )Cc (Jr−2 ⊗ IR2 ) ∈
/ P2r+1 ,
m(Ur ) = 2, and ℓ2r+1 (Ur2 ) = s + 1 = ⌈log2 r⌉ + 1.
(c) Conjugating CUr by I ⊗ K ∈ C2 (2r + 2) (with K = r−1
i=0 CNOTR2,i →R1,i ) under the qubit
ordering (q0 , c, u0 , v0 , . . . , ur−1 , vr−1 ) makes (I ⊗ K)CUr (I ⊗ K)† a lower-unitriangular
update inside the Sylow 2-subgroup G2r+2 . Consequently, CUr ∈ C∞ (2r +2) unconditionally,
and
ℓ2r+2 (CUr ) ≥ 2 + ℓ2r+1 (Ur2 ) = ⌈log2 r⌉ + 3.
Q

m+1

Ur for every m ≥ 3, we have for all k ≥ 3 and
(d) Setting Ur,2 := Ur and Ur,m := eiπ/2
m ≥ 2 that Ur,m ∈ C3 (2r + 1) ⊆ Ck (2r + 1), m(Ur,m ) = m, CUr,m ∈ C∞ (2r + 2), and
 r→∞

ℓ2r+2 (CUr,m ) ≥ max ⌈log2 r⌉ + 3, m + 2 −−−→ ∞.
4


Combining Theorem 1.1, Theorem 1.2, and the k = 2 classification of [10] immediately yields
the sharp boundedness dichotomy.
Theorem 1.3 (Sharp Boundedness Phase Transition). For integers k ≥ 2 and m ≥ 0, modulo
the k = 2 upper bound L(n, 2, m) ≤ m + 2 of [10],
sup L(n, k, m) < ∞ ⇐⇒ k = 2 or m ≤ 1.
n≥1

In the bounded regime, L(n, k, 0) = 2, L(n, k, 1) = k + 1, and L(n, 2, m) = m + 2 (m ≥ 1) for
all n ≥ 1. In the unbounded regime (k ≥ 3 and m ≥ 2), the self-contained bound L(n, k, m) ≥
max(⌈log2 ⌊(n − 1)/2⌋⌉ + 3, m + 2) holds unconditionally for all n ≥ 7 independently of [10].
Next, we pinpoint the exact qubit threshold where the naive single-qubit bound max(k +
1, m + 2) first fails.
Theorem 1.4 (Single-Qubit Ceiling and Minimal Two-Qubit Separation).
2 and every m ≥ 1,
L(1, k, m) = max(k + 1, m + 2).
k−1

(b) For every k ≥ 3, let Zk := diag(1, eiπ/2

(a) For every k ≥

) and define the two-qubit gate

k

Vek := e−iπ/2 SWAP ·(Zk ⊗ X) ∈ Ck (2).

(4)

Then Vek2 = (X ⊗ X)(Zk ⊗ Zk† ), Vek4 = I4 , m(Vek ) = 2, ℓ2 (Vek ) = ℓ2 (Vek2 ) = k, and ℓ3 (C Vek ) =
k + 2. In particular, for every k ≥ 3,

L(2, k, 2) ≥ k + 2 > max(k + 1, 4) = L(1, k, 2).
Finally, we unify the C∞ membership mechanism of Theorem 1.2 with the non-semi-Clifford
HRT26 family [8] through a general Sylow 2-subgroup hierarchy theorem.
Theorem 1.5 (Sylow 2-Subgroup Hierarchy Theorem and Exact HRT26 Resolution).
(a) Let H ≤ U (2n ) be any finite 2-group containing Pn , and let {Zr (H)}r≥0 be its zeroindexed upper central series (Z0 (H) = Z(H), Zr+1 (H)/Zr (H) = Z(H/Zr (H))). Then
Zr (H) ⊆ Cr+2 (n) for all r ≥ 0, and hence H ⊆ C∞ (n). In particular, let Qn be the
diagonal group {diag(ia0 , . . . , ia2n −1 ) : ax ∈ Z4 } and let Gn ≤ S2n be the Sylow 2-subgroup
of Boolean bijections with strictly lower-triangular update π(x)i = xi ⊕ fi (x0 , . . . , xi−1 ).
e n := Qn ⋊ Gn is a finite 2-group of order 23·2n −1 satisfying Pn ≤ G
e n ⊆ C∞ (n), every
Then G
π ∈ Gn satisfies Uπ ∈ C∞ (n) and C(Uπ ) ∈ C∞ (n+1), and in particular every staircase-form
Toffoli network U on n qubits (with respect to a fixed qubit ordering in which every gate’s
controls precede its target) satisfies CU ∈ C∞ (n + 1).
(b) For every integer r ≥ 3, let n = 2r − 1 qubits be indexed by nonempty subsets S ⊆ {1, . . . , r}
ordered by increasing bitmask, and define the divided-square bijection πr : Fn2 → Fn2 in the
truncated polynomial ring Rr = F2 [t1 , . . . , tr ]/(t21 , . . . , t2r ) by πr (u) = u + γ2 (u), i.e.,
πr (u)S := uS ⊕

M

(5)

uA uB .

A⊔B=S
A,B̸=∅, A<lex B

Then UrDP := Uπr−1 (|y⟩ 7→ |πr−1 (y)⟩) is identically equal to the He–Robitaille–Tan staircase
Toffoli gate UrHRT of [8, Proposition 5.2]. Moreover, πr , πr−1 ∈ Gn , UrHRT ∈ C3 (2r − 1), the
Boolean degree of (πr−1 (y))[r] equals r, ℓ2r −1 ((UrHRT )† ) ≥ r + 1, and by Part (a),
C(UrHRT ) ∈ C∞ (2r )

unconditionally, with

ℓ2r C(UrHRT ) ≥ r + 3.


Theorem 1.5(b) settles the open HRT26 dichotomy from [10, 12] for the exact gates UrHRT
of [8]: C(UrHRT ) always belongs to C∞ (2r ) (ruling out the non-membership branch) while its
hierarchy level grows at least as r + 3 = log2 (n + 1) + 3 (sharpening the conditional r + 2 bound
of [12]).
5


1.2

Structure of the Paper

Section 2 establishes notation, the discrete Pauli phase convention, Clifford left/right invariance,
the Block-Diagonal Lemma, the Universal Periodicity Lower Bound, and the Control-Phase
Stability Lemma. Section 3 proves Theorem 1.1. Section 4 proves Theorems 1.2 and 1.3 via
the Pascal–Dihedral factorization Jr = Mr Nr and explicit interleaved lower-unitriangularization.
Section 5 proves Theorem 1.4, including the cyclotomic norm obstruction on one qubit and the
exact two-qubit separation gate Vek . Section 6 proves Theorem 1.5. Section 7 documents our formal
verification in Lean 4.36.0 pure-Init, exact zero-float Python suite, 85-digit interval-arithmetic
audit, and open questions.

2

Preliminaries and Foundational Lemmas

2.1

The Discrete Clifford Hierarchy and Controlled Operators

Throughout, n ≥ 1 denotes the number of qubits and U (2n ) the unitary group on (C2 )⊗n . Let
Pn := {±1, ±i} · {I, X, Y, Z}⊗n be the discrete n-qubit Pauli group. Note that every P ∈ Pn
satisfies P 2 ∈ {±I} and P † ∈ {±P }. We follow the standard discrete convention [1, 2, 4, 10]:
C1 (n) := Pn ,

Ck (n) := U ∈ U (2n ) : U Pn U † ⊆ Ck−1 (n)


(k ≥ 2),

and C∞ (n) := k≥1 Ck (n). Note that C1 (n) ⊆ C2 (n) ⊆ · · · is an increasing chain, and for every
k ≥ 2 the set Ck (n) is invariant under arbitrary global phases U 7→ eiθ U . For U ∈ C∞ (n), its
exact Clifford-hierarchy level is ℓn (U ) := min{k ≥ 1 : U ∈ Ck (n)} (with ℓn (U ) = ∞ if U ∈
/ C∞ (n)).
Its Pauli periodicity is

m
m(U ) := min m ≥ 0 : U 2 ∈ Pn ,
S

with m(U ) = ∞ if no such m exists. Note carefully that under the discrete convention C1 (n) =
Pn , global phases affect m(U ) and ℓn+1 (CU ): for P (θ) := diag(1, eiθ ), we have C(eiθ U ) =
(P (θ) ⊗ In )CU . In particular, for every integer r ≥ 1, the single-qubit diagonal phase gate
r−1
Zr := diag(1, eiπ/2 ) = P (π/2r−1 ) has exact level ℓ1 (Zr ) = r (so Z1 = Z, Z2 = S, Z3 = T ).
On (n + 1) qubits with control qubit 0 and target register of n qubits, we pair the controlled
operator CU of (1) with the anti-diagonal operator
Ω(V ) := |0⟩⟨1| ⊗ V + |1⟩⟨0| ⊗ V =
†

0
V

V†
0

!

∈ U (2n+1 )

(6)

for any V ∈ U (2n ). Note that Ω(V ) is always Hermitian and unitary (Ω(V )2 = I2n+1 ), and
Ω(V ) = X0 diag(V, V † ), where we reserve X0 := X ⊗ In , Z0 := Z ⊗ In , Y0 := Y ⊗ In for singlequbit Paulis on the control qubit 0 and write P0 ⊗ Q (P0 ∈ {I, X, Y, Z}, Q ∈ Pn ) for general
tensor-product Paulis in Pn+1 .
Lemma 2.1 (Standard Closure and Block Identities). Let n ≥ 1, k ≥ 1, U, V ∈ U (2n ), and
Q ∈ Pn .
(a) Clifford left/right invariance: If C1 , C2 ∈ C2 (n) and U ∈ Ck (n) with k ≥ 2, then C1 U C2 ∈
Ck (n). For k ≥ 1 and P1 , P2 ∈ Pn , P1 U P2 ∈ Ck (n) and C1 U C1† ∈ Ck (n).
(b) Tensor embedding: If U ∈ Ck (n), then I ⊗ U ∈ Ck (n + 1).
(c) Controlled Pauli level: For every P ∈ Pn , Ω(P ) ∈ Pn+1 = C1 (n + 1) and CP ∈ C2 (n + 1).

6


(d) Block conjugation identities: Let εQ ∈ {+1, −1} be defined by Q† = εQ Q, and set zQ :=
I2n+1 if εQ = 1 and zQ := −Z0 if εQ = −1 (so zQ ∈ Pn+1 ). Then:
CU (I ⊗ Q)(CU )† = (I ⊗ Q) C Q† U QU † ,

(7)

CU (Z ⊗ Q)(CU )† = Z0 · CU (I ⊗ Q)(CU )† ,

(8)


†

CU (X ⊗ Q)(CU ) = zQ · Ω(U Q),

(9)

CU (Y ⊗ Q)(CU )† = CU (X ⊗ Q)(CU )† · (iZ0 ),
†

†

†

(10)

Ω(V )(I ⊗ Q)Ω(V ) = diag(V QV, V QV ),

(11)

Ω(V )(Z ⊗ Q)Ω(V )† = (−Z0 ) · Ω(V )(I ⊗ Q)Ω(V )† ,

(12)

†

Ω(V )(X ⊗ Q)Ω(V ) = zQ · Ω(V QV ),

(13)

Ω(V )(Y ⊗ Q)Ω(V )† = Ω(V )(X ⊗ Q)Ω(V )† · (−iZ0 ).

(14)

Proof. Parts (a) and (b) follow by straightforward induction on k using (C1 U C2 )P (C1 U C2 )† =
C1 (U (C2 P C2† )U † )C1† , the fact that C2 (n) is a group normalizing Pn , and the tensor decomposition
of Pn+1 . For (c), write P = αP0 with α ∈ {±1, ±i} and P0 ∈ {I, X, Y, Z}⊗n Hermitian.
If α ∈ {±1}, then P † = P so Ω(P ) = X ⊗ P ∈ Pn+1 ; if α ∈ {±i}, then P † = −P so
Ω(P ) = (−iY ) ⊗ P ∈ Pn+1 . Similarly, CP = (P (arg α) ⊗ In )CP0 , where P (arg α) ∈ ⟨S⟩ ⊆ C2 (1)
and CP0 ∈ C2 (n + 1) (since CP0 (I ⊗ Q)CP0† = ±(I ⊗ Q) or ±(Z ⊗ Q), and CP0 (X ⊗ Q)CP0† =
zQ Ω(P0 Q) ∈ Pn+1 ). Part (d) is direct 2 × 2 block matrix multiplication, noting for (9) that
†

CU (X ⊗ Q)(CU ) =

0 QU †
UQ
0

!

=

0 εQ (U Q)†
UQ
0

!

= zQ Ω(U Q),

for (13) that (V QV )† = V † Q† V † = εQ V † QV † , and for (10) and (14) that Y ⊗ Q = (X ⊗ Q)(iZ0 )
while CU commutes with Z0 and Ω(V ) anticommutes with Z0 .

2.2

Block-Diagonal Lemma, Padding Invariance, Periodicity Bound, and
Control-Phase Stability

Lemma 2.2 (Block-Diagonal and Padding Lemma [10]). Let A, B ∈ U (2n ) and k ≥ 1.
(a) If diag(A, B) ∈ Ck (n+1), then A ∈ Ck (n) and B ∈ Ck (n). Consequently, if Ω(V ) ∈ Ck (n+1),
then V ∈ Ck (n) and V † ∈ Ck (n).
(b) Padding invariance: For every p ≥ 1, A ⊗ I2p ∈ Ck (n + p) if and only if A ∈ Ck (n); hence
ℓn+p (A ⊗ I2p ) = ℓn (A).
Proof. For (a), we induct on k ≥ 1. For k = 1, any block-diagonal element diag(A, B) ∈ Pn+1 has
the form I ⊗ P or Z ⊗ P for some P ∈ Pn , so A = P ∈ Pn and B = ±P ∈ Pn . For k ≥ 2 and any
Q ∈ Pn , diag(A, B)(I ⊗ Q) diag(A, B)† = diag(AQA† , BQB † ) ∈ Ck−1 (n + 1); by the induction
hypothesis, AQA† , BQB † ∈ Ck−1 (n) for every Q ∈ Pn , hence A, B ∈ Ck (n). The statement for
Ω(V ) follows from Ω(V ) = X0 diag(V, V † ) and Lemma 2.1(a). For (b), it suffices by induction on
p to treat p = 1: A ⊗ I2 is conjugate via a qubit-permutation Clifford to I2 ⊗ A = diag(A, A),
which belongs to Ck (n + 1) if and only if A ∈ Ck (n) by Lemma 2.1(b) and Part (a).
Proposition 2.3 (Universal Periodicity Lower Bound). For every n ≥ 1 and every U ∈ U (2n )
with m(U ) ≥ 1 (including m(U ) = ∞),
ℓn+1 (CU ) ≥ m(U ) + 2.
In particular, if CU ∈ C∞ (n + 1), then m(U ) < ∞. (Its inductive skeleton over the axiomatized
interface ControlledExt is checked in Lean 4 as periodicity_lower_bound.)
7


Proof. Define A0 := CU and Ar+1 := Ar X0 A†r for r ≥ 0. By (9) and (13) with Q = In ,
r
A1 = Ω(U ) and inductively Ar+1 = Ω(U 2 ) for every r ≥ 0. Suppose for contradiction
that CU ∈ CL (n + 1) for some finite L ≤ m(U ) + 1 (with L ≥ 2, since U ∈
/ Pn precludes
L−2
L−2
CU ∈ Pn+1 ). Then AL−1 = Ω(U 2 ) ∈ C1 (n + 1) = Pn+1 , so Lemma 2.2 yields U 2
∈ Pn .
Since 0 ≤ L − 2 < m(U ), this contradicts the minimality of m(U ).
We next establish the Control-Phase Stability Lemma, which allows lifting controlled gates
across arbitrary dyadic global phases without losing C∞ membership and with an exact level
ceiling. (Its recursive induction over ControlledExt, for arbitrary integer numerator a ∈ Z, is
checked in Lean 4 as omega_phase_stability and ctrl_phase_stability.)
Lemma 2.4 (Control-Phase Stability Lemma). Let n ≥ 1, t ≥ 0, a ∈ Z, and U, V ∈ U (2n ).
t

(a) If Ω(V ) ∈ CL (n + 1) (L ≥ 1), then Ω(eiπa/2 V ) ∈ Cmax(L,t) (n + 1).
(b) If CU ∈ CL (n + 1) (L ≥ 2), then for every m ≥ 0,
m+1

C eiπa/2

U ∈ Cmax(L,m+2) (n + 1).


Proof. For (a), we induct on t ≥ 0 simultaneously for all L ≥ 1, a ∈ Z, and V ∈ U (2n ). When t ≤
t
1, α := eiπa/2 ∈ {±1, ±i}; writing Ω(αV ) = diag(α−1 , α)Ω(V ) and noting that diag(α−1 , α) ∈
{I, −I, −iZ0 , iZ0 } ⊆ Pn+1 , Lemma 2.1(a) gives Ω(αV ) ∈ CL (n + 1) = Cmax(L,t) (n + 1).
t
For t ≥ 2, let V ′ := eiπa/2 V and M := max(L, t) ≥ 2. Every Pauli P ∈ Pn+1 equals P0 ⊗ Q
with P0 ∈ {I, Z, X, Y } and Q ∈ Pn . We verify Ω(V ′ )P Ω(V ′ )† ∈ CM −1 (n + 1) in all four cases:
t

• P0 = I: By (11), the scalar phase eiπa/2 cancels completely, so Ω(V ′ )(I ⊗ Q)Ω(V ′ )† =
Ω(V )(I ⊗ Q)Ω(V )† . If L = 1 this lies in Pn+1 ⊆ CM −1 (n + 1); if L ≥ 2 it lies in
CL−1 (n + 1) ⊆ CM −1 (n + 1).
• P0 = Z: By (12), this equals (−Z0 ) times the P0 = I case, hence lies in CM −1 (n + 1).
t−1

• P0 = X: By (13), Ω(V ′ )(X ⊗ Q)Ω(V ′ )† = zQ Ω(V ′ QV ′ ), which equals zQ Ω(eiπa/2 V QV ).
Since Ω(V )(X ⊗ Q)Ω(V )† = zQ Ω(V QV ) lies in Cmax(1,L−1) (n + 1), we have Ω(V QV ) ∈
Cmax(1,L−1) (n + 1). By the induction hypothesis at t − 1,
t−1

Ω(eiπa/2

V QV ) ∈ Cmax(max(1,L−1), t−1) (n + 1) = CM −1 (n + 1)

(as t ≥ 2 implies t − 1 ≥ 1). Left multiplication by zQ ∈ Pn+1 preserves CM −1 (n + 1).
• P0 = Y : By (14), this is the P0 = X case right-multiplied by −iZ0 ∈ Pn+1 , hence lies in
CM −1 (n + 1).
Thus Ω(V ′ ) ∈ CM (n + 1), completing the induction for (a).
m+1
For (b), let U ′ := eiπa/2
U and M := max(L, m + 2) ≥ 2. Checking CU ′ (P0 ⊗ Q)(CU ′ )† ∈
CM −1 (n + 1): for P0 ∈ {I, Z}, the global phase cancels in (7)–(8), yielding an element of
m+1
CL−1 (n+1) ⊆ CM −1 (n+1). For P0 = X, (9) yields zQ Ω(eiπa/2
U Q). Since CU (X ⊗Q)(CU )† =
zQ Ω(U Q) ∈ CL−1 (n + 1), we have Ω(U Q) ∈ CL−1 (n + 1), and Part (a) at t = m + 1 gives
m+1
Ω(eiπa/2
U Q) ∈ Cmax(L−1,m+1) (n + 1) = CM −1 (n + 1). The case P0 = Y follows from (10).
We also recall the exact characterization of diagonal Clifford-hierarchy gates due to Cui,
Gottesman, and Krishna [4]: up to global phase (for k ≥ 2, and with c∅ ∈ {0, 1, 2, 3} at k = 1),
a diagonal gate D = diag(exp(iπϕ(x))) with ϕ : Fn2 → R/2Z belongs to Ck (n) if and only if
P
cS Q
ϕ(x) has a binary polynomial expansion ϕ(x) = S⊆[n] 2k−|S|
j∈S xj (cS ∈ Z, where terms with
|S| > k vanish); in particular, a ±1-valued diagonal gate D = diag((−1)f (x) ) for a Boolean
function f : Fn2 → F2 satisfies ℓn (D) = deg(f ) whenever deg(f ) ≥ 1. Moreover, the diagonal
subset Dk (n) := Ck (n) ∩ Diag(2n ) is an abelian group for every k ≥ 1.
8


3

Universal m ≤ 1 Collapse: Proof of Theorem 1.1

The central obstacle in bounding ℓn+1 (CU ) when k ≥ 3 is that Ck (n) is not closed under
multiplication, so a conjugation check on Pauli generators does not suffice. When m(U ) = 1,
however, the involution-up-to-Pauli condition U 2 ∈ Pn couples the X0 -conjugation Ω(U Q) back
to a lower-level involution-up-to-sign C ∈ Ck−1 (n) with C 2 ∈ {±I}. We capture this exact
recursive invariant in the following lemma (whose inductive skeleton over ControlledExt is
checked in Lean 4 as descending_commutator_step).
Lemma 3.1 (Descending-Commutator Conjugation Lemma). For every n ≥ 1, every k ≥ 1,
every C ∈ Ck (n) satisfying C 2 = sIn (s ∈ {+1, −1}), and every P ∈ Pn :
Ω(P † C) ∈ Ck (n + 1)

and

C(P † C) ∈ Ck+1 (n + 1).

Proof. We proceed by induction on k ≥ 1. For k = 1, both P † and C lie in Pn , so P † C ∈ Pn ,
and Lemma 2.1(c) gives Ω(P † C) ∈ C1 (n + 1) and C(P † C) ∈ C2 (n + 1).
Now assume the lemma holds for k ≥ 1, and let C ∈ Ck+1 (n) with C 2 = sIn (s ∈ {±1}) and
P ∈ Pn . Set V := P † C.
Step 1: Proof that Ω(V ) ∈ Ck+1 (n + 1). Let P0 ⊗ Q ∈ Pn+1 (P0 ∈ {I, Z, X, Y }, Q ∈ Pn ). We
show Ω(V )(P0 ⊗ Q)Ω(V )† ∈ Ck (n + 1):
• P0 = I: Since C 2 = sIn , we have C † = sC. Because P, Q ∈ Pn , there is a sign εP,Q ∈ {±1}
such that P QP † = εP,Q Q. Therefore
V † QV = C † P QP † C = (sC)(εP,Q Q)(sC † ) = εP,Q CQC † ,

V QV † = P † (CQC † )P.

Let zP,Q := I2n+1 if εP,Q = 1 and zP,Q := −Z0 if εP,Q = −1 (so zP,Q ∈ Pn+1 acts as εP,Q
on |0⟩ and +1 on |1⟩). Then (11) yields
Ω(V )(I ⊗ Q)Ω(V )† = C(P † ) · zP,Q (I ⊗ CQC † ) · C(P ).


Since C ∈ Ck+1 (n), we have CQC † ∈ Ck (n), so I ⊗ CQC † ∈ Ck (n + 1) by Lemma 2.1(b).
Multiplying by zP,Q ∈ Pn+1 and conjugating by the Clifford gate C(P † ) ∈ C2 (n + 1)
preserves Ck (n + 1) by Lemma 2.1(a).
• P0 = Z: Follows from (12) and the P0 = I case.
• P0 = X: By (13), Ω(V )(X ⊗ Q)Ω(V )† = zQ Ω(V QV ). Using C = sC † and centrality of
s ∈ {±1}, we rewrite V QV as
V QV = P † CQP † C = (sP )† · C(QP † )C † = (P ′ )† C ′ ,
where P ′ := sP ∈ Pn and C ′ := C(QP † )C † . Since QP † ∈ Pn and C ∈ Ck+1 (n), we have
C ′ ∈ Ck (n), and (C ′ )2 = C(QP † )2 C † = (QP † )2 ∈ {±In }. By the induction hypothesis at
level k, Ω((P ′ )† C ′ ) ∈ Ck (n + 1). Left multiplication by zQ ∈ Pn+1 preserves Ck (n + 1).
• P0 = Y : Follows from (14) and the P0 = X case.
This proves Ω(P † C) ∈ Ck+1 (n + 1) for all C ∈ Ck+1 (n) with C 2 = ±In and all P ∈ Pn .
Step 2: Proof that C(V ) ∈ Ck+2 (n+1). For any P0 ⊗Q ∈ Pn+1 , we show C(V )(P0 ⊗Q)C(V )† ∈
Ck+1 (n + 1):
• P0 = I: By (7), C(V )(I ⊗ Q)C(V )† = (I ⊗ Q) C(Q† V QV † ). Direct substitution gives
Q† V QV † = Q† P † (CQC † )P = P † · (P QP † )† (CQC † ) · P.
Hence

C(Q† V QV † ) = C(P † ) · C (P QP † )† (CQC † ) · C(P ).


Since P QP † ∈ Pn , CQC † ∈ Ck (n), and (CQC † )2 = Q2 ∈ {±In }, the induction hypothesis
at level k yields C((P QP † )† (CQC † )) ∈ Ck+1 (n + 1). Conjugating by the Clifford gate
C(P † ) ∈ C2 (n + 1) and left-multiplying by I ⊗ Q ∈ Pn+1 keeps the result in Ck+1 (n + 1).
9


• P0 = Z: Follows from (8) and the P0 = I case.
• P0 = X: By (9), C(V )(X ⊗ Q)C(V )† = zQ Ω(V Q). Rewrite
V Q = P † CQ = (Q† P )† · (Q† CQ).
Here P ′′ := Q† P ∈ Pn , C ′′ := Q† CQ ∈ Ck+1 (n) (by Lemma 2.1(a)), and (C ′′ )2 =
Q† C 2 Q = sIn . Applying Step 1 (already proved at level k + 1) to (C ′′ , P ′′ ) yields Ω(V Q) =
Ω((P ′′ )† C ′′ ) ∈ Ck+1 (n + 1), and left multiplication by zQ ∈ Pn+1 preserves Ck+1 (n + 1).
• P0 = Y : Follows from (10) and the P0 = X case.
Thus C(P † C) ∈ Ck+2 (n + 1), completing the induction.
Proof of Theorem 1.1. Part (a): If U ∈ Ck (n) has m(U ) = 0, then U ∈ Pn , so CU ∈ C2 (n + 1)
by Lemma 2.1(c). Conversely, X ⊗ In−1 ∈ Pn ⊆ Ck (n) has m = 0 and C(X ⊗ In−1 ) =
CNOT0→1 ⊗In−1 ∈ C2 (n + 1) \ C1 (n + 1), so L(n, k, 0) = 2.
Part (b): Let U ∈ Ck (n) (k ≥ 2) satisfy U 2 = P∗ ∈ Pn (note this covers both P∗ = ±P0 and
P∗ = ±iP0 ). We prove CU ∈ Ck+1 (n + 1) by verifying CU (P0 ⊗ Q)(CU )† ∈ Ck (n + 1) for all
P0 ∈ {I, Z, X, Y } and Q ∈ Pn .
• P0 = I: By (7), CU (I ⊗ Q)(CU )† = (I ⊗ Q)C(Q† (U QU † )). Since C1 := U QU † ∈ Ck−1 (n)
satisfies C12 = U Q2 U † = Q2 ∈ {±In }, Lemma 3.1 at level k − 1 gives C(Q† C1 ) ∈ Ck (n + 1),
and left multiplication by I ⊗ Q preserves Ck (n + 1).
• P0 = Z: Follows from (8) and the P0 = I case.
• P0 = X: By (9), CU (X ⊗ Q)(CU )† = zQ Ω(U Q). It suffices to prove Ω(U Q) ∈ Ck (n + 1),
which we check by conjugating every P1 ⊗ R ∈ Pn+1 (P1 ∈ {I, Z, X, Y }, R ∈ Pn ) into
Ck−1 (n + 1):
– P1 = I: Because U 2 = P∗ , we have U † = P∗† U and U = U † P∗ . Hence
(U Q)† R(U Q) = Q† P∗† (U RU † )P∗ Q = (P∗ Q)† (U RU † )(P∗ Q),
(U Q)R(U Q)† = εQ,R U RU † ,
where QRQ† = εQ,R R (εQ,R ∈ {±1}). Define zQ,R ∈ {I, Z0 } ⊆ Pn+1 acting as +1 on
|0⟩ and εQ,R on |1⟩, and let K0 := X0 C((P∗ Q)† )X0 ∈ C2 (n + 1). Then (11) gives
Ω(U Q)(I ⊗ R)Ω(U Q)† = K0 · zQ,R (I ⊗ U RU † ) · K0† .


Since U RU † ∈ Ck−1 (n), Lemma 2.1(a)–(b) places this in Ck−1 (n + 1).
– P1 = Z: Follows from (12) and P1 = I.
– P1 = X: By (13), Ω(U Q)(X ⊗ R)Ω(U Q)† = zR Ω(U QRU Q). Using U = U † P∗ and
setting P ′ := P∗ Q ∈ Pn , we rewrite
U QRU Q = U QRU † P∗ Q = P ′ · (P ′ )† (U (QR)U † )P ′ = ((P ′ )† )† · C ′ ,


where C ′ := (P ′ )† (U (QR)U † )P ′ ∈ Ck−1 (n) (since QR ∈ Pn and U ∈ Ck (n)) satisfies
(C ′ )2 = (QR)2 ∈ {±In }. By Lemma 3.1 at level k − 1, Ω(U QRU Q) ∈ Ck−1 (n + 1),
and multiplying by zR ∈ Pn+1 preserves Ck−1 (n + 1).
– P1 = Y : Follows from (14) and P1 = X.
• P0 = Y : Follows from (10) and the P0 = X case.

10


This completes the proof that CU ∈ Ck+1 (n + 1) (its inductive skeleton over ControlledExt is
checked as universal_m1_collapse in Lean 4).
k
k
Part (c): Consider Wk := diag(e−iπ/2 , eiπ/2 )X for k ≥ 2. Direct multiplication gives
k
Wk2 = I2 ∈ P1 , while Wk ∈
/ P1 since eiπ/2 ∈
/ {±1, ±i} for k ≥ 2; hence m(Wk ) = 1. Moreover,
Wk ZWk† = −Z ∈ C1 (1), and
k−1

Wk XWk† = diag(e−iπ/2

k−1

, eiπ/2

k−1

)X = e−iπ/2

Zk−1 X,

which has exact level ℓ1 (Wk XWk† ) = ℓ1 (Zk−1 ) = k − 1 (since k − 1 ≥ 1, and for k = 2,
e−iπ/2 Z1 X = −iZX = Y ∈ C1 (1) while W2 = diag(e−iπ/4 , eiπ/4 )X ∈
/ P1 ). Hence ℓ1 (Wk ) = k.
Finally, (7) gives
k−1

CWk (I ⊗ X)(CWk )† = (I ⊗ X) C diag(eiπ/2
k−1

k−1

, e−iπ/2

k−1

k−1

) .


k−1

The diagonal gate D := C(diag(eiπ/2 , e−iπ/2 )) = diag(1, 1, eiπ/2 , e−iπ/2 ) has binary
1
1
phase polynomial ϕ(x0 , x1 ) = 2k−1
x0 − 2k−2
x0 x1 (mod 2). By the Cui–Gottesman–Krishna
diagonal level theorem [4] (or directly via k − 1 conjugations by X ⊗ I1 ), ℓ2 (D) = k. Therefore
ℓ2 (CWk ) ≥ k + 1, and by Part (b), ℓ2 (CWk ) = k + 1. Padding with In−1 preserves both ℓn , m,
and ℓn+1 , proving L(n, k, 1) = k + 1 for all n ≥ 1 and k ≥ 2.

4

Unbounded Semi-Clifford Jump: Proofs of Theorems 1.2
and 1.3

We now construct the explicit family of semi-Clifford permutation gates Ur ∈ C3 (2r + 1) with
m(Ur ) = 2 whose controlled extensions remain in C∞ (2r + 2) while their hierarchy level diverges
without bound.

4.1

The Characteristic-2 Pascal–Dihedral Factorization

For every r ≥ 1, let Sr ∈ Mr (F2 ) be the subdiagonal shift matrix (Sr )i,j = δi,j+1 (0 ≤ i, j < r),
and let Jr := Ir + Sr ∈ GL(r, F2 ) be the single r × r Jordan block. Define the lower-unitriangular
Pascal matrix Nr ∈ GL(r, F2 ) and the shifted Pascal matrix Mr ∈ GL(r, F2 ) by
(Nr )i,j :=

i
j

!

mod 2,




δi,0

j = 0,
(Mr )i,j := 0
j ≥ 1, i = 0,


 i−1  mod 2 i, j ≥ 1,
j−1

so Mr = 1 ⊕ Nr−1 for r ≥ 1. By Lucas’s theorem,
binary.

(15)

i
j ≡ 1 (mod 2) if and only if (j & i) = j in

Lemma 4.1 (Pascal–Dihedral Factorization and Exact Frobenius Order). For every integer
r ≥ 1:
s

s

(a) Frobenius order: For every s ≥ 0, Jr2 = Ir + Sr2 . Consequently, ord(Jr ) = 2⌈log2 r⌉ .
(b) Involutions and dihedral product: Nr2 = Ir , Mr2 = Ir , and Mr Nr = Jr . Moreover, both Mr
and Nr are lower-unitriangular, and Mr ̸= Ir for every r ≥ 3.
(c) Dihedral conjugation law: Mr Nr Mr = Nr Jr−2 .
Proof. Part (a): In characteristic 2, (Ir + A)2 = Ir + A2 for any matrix A ∈ Mr (F2 ); induction
s
s
s
on s gives Jr2 = Ir + Sr2 . Since (Srk )i,j = δi,j+k , we have Sr2 = 0 if and only if 2s ≥ r, i.e.,
s ≥ ⌈log2 r⌉. Thus ord(Jr ) = 2⌈log2 r⌉ .
11


Part (b): For any 0 ≤ i, j < r,
(Nr2 )i,j =

i
X
k=j

i
k

!

k
j

!

i
i X
i−j
j k=j k − j

!

=

!

!

i i−j
2
≡ δi,j
j

=

(mod 2),

so Nr2 = Ir and therefore Mr2 = (1 ⊕ Nr−1 )2 = 1 ⊕ Ir−1 = Ir . For M
N , row i = 0 gives
 r r 
(Mr Nr )0,j = (Nr )0,j = δ0,j = (Jr )0,j . For i ≥ 1, Pascal’s recurrence kj = k−1
+ k−1
j
j−1 (with
k−1
−1 = 0) yields over F2 :

(Mr Nr )i,j =

i
X
k=1

i−1
k−1

!

k
j

!

=

i−1
X
i−1
l=0

!

l

l
j

!

+

!
i−1
X
i−1
l=0

l

!

l
j−1

≡ δi−1,j + δi−1,j−1 = (Jr )i,j ,
using (Nr2 )i−1,j = δi−1,j and (Nr2 )i−1,j−1 = δi−1,j−1 (with
the second
sum empty for j = 0).


Lower-unitriangularity of Nr and Mr is immediate from ii = 1 and ji = 0 for i < j. For r ≥ 3,

(Mr )2,1 = 10 = 1 ̸= 0 = (Ir )2,1 , so Mr ̸= Ir .
Part (c): Since Mr Nr = Jr and Mr2 = Nr2 = Ir , we have Nr Mr = (Mr Nr )−1 = Jr−1 , whence
Nr Jr−2 = Nr (Nr Mr )(Nr Mr ) = Nr2 Mr Nr Mr = Mr Nr Mr .
Remark 4.2. Equivalently, Mr is the matrix of the involutory algebra automorphism S 7→
P
j
−1 of F [S]/(S r ) in the monomial basis {1, S, . . . , S r−1 }, because
f (S) = r−1
2
j=1 S = S(1 + S)

i−1
[S i ]f (S)j = j−1
mod 2 for j ≥ 1. Every statement in Lemma 4.1 is proved universally for all r
in Lean 4 (CliffordJump/DihedralJordan.lean).

4.2

Explicit Interleaving and Proof of Theorems 1.2 and 1.3

Proof of Theorem 1.2. Fix r ≥ 3 and set s := ⌈log2 r⌉ ≥ 2. Part (a) is Lemma 4.1.
Part (b): In the definition Ur = SWAPR1 ↔R2 ·Cc (Mr ⊗Mr )·(Ic ⊗IR1 ⊗Nr ), both SWAPR1 ↔R2
and Ic ⊗ IR1 ⊗ Nr are linear reversible CNOT circuits in C2 (2r + 1). Since Mr ⊗ Mr ∈ C2 (2r)
satisfies (Mr ⊗ Mr )2 = I2r ∈ P2r , Theorem 1.1(b) yields Cc (Mr ⊗ Mr ) ∈ C3 (2r + 1). By Clifford
left/right invariance (Lemma 2.1(a)), Ur ∈ C3 (2r + 1). Moreover, Ur is semi-Clifford: because
(Ir + Mr )2 = Ir + Mr2 = 0 over F2 , the Jordan canonical form of Mr in GL(r, F2 ) is a direct sum
of 2 × 2 CNOT blocks ( 11 01 ) and 1 × 1 identity blocks; hence Cc (Mr ⊗ Mr ) is Clifford-conjugate
to a product of commuting Toffoli gates on disjoint target qubits, which Hadamard gates on the
targets diagonalize into commuting CCZ gates in D3 (2r + 1). Furthermore, because Ic ⊗ IR1 ⊗ Nr
commutes with Xc ⊗ I2r , Mr† = Mr , and SWAPR1 ↔R2 commutes with Mr ⊗ Mr ,
Ur (Xc ⊗ I2r )Ur† = Xc ⊗ (Mr ⊗ Mr ) ∈
/ P2r+1 ,
as Mr ̸= Ir implies Mr ⊗ Mr is a nontrivial CNOT circuit. Thus ℓ2r+1 (Ur ) = 3.
On computational basis states |c, x, y⟩ (c ∈ F2 , x, y ∈ Fr2 ), Ur acts as
Ur : (c, x, y) 7−→ c, Mrc Nr y, Mrc x .


Iterating twice and using Mr2 = Ir and Lemma 4.1(c) gives
Ur2 : (c, x, y) 7−→ c, Mrc Nr Mrc x, Nr y = c, Nr Jr−2c x, Nr y ,


so Ur2 = (Ic ⊗Nr ⊗Nr ) Cc (Jr−2 ⊗IR2 ), and squaring once more yields Ur4 = I (formalized in Lean 4
as gateUr_pow2 and gateUr_pow4_eq_id). Since s ≥ 2, ord(Jr ) = 2s ≥ 4 implies ord(Jr−2 ) =
2s−1 ≥ 2, so Jr−2 =
̸ Ir and Ur2 ∈
/ P2r+1 , giving m(Ur ) = 2. Moreover, as a linear reversible circuit
t
t
−2
−2
2
Jr ∈ C2 (r) satisfies (Jr ) ∈ Pr ⇐⇒ (Jr−2 )2 = Ir ⇐⇒ t ≥ s − 1, so m(Jr−2 ) = s − 1 ≥ 1. By
Clifford left invariance (Lemma 2.1(a)), padding invariance (Lemma 2.2(b)), and Proposition 2.3
12


we have the self-contained lower bound ℓ2r+1 (Ur2 ) = ℓr+1 (Cc (Jr−2 )) ≥ (s−1)+2 = s+1; combining
with the k = 2 upper bound of [10] gives exact equality ℓ2r+1 (Ur2 ) = s + 1 = ⌈log2 r⌉ + 1.
Q
Part (c): Let K := r−1
i=0 CNOTR2,i →R1,i ∈ C2 (2r+1) be the linear bijection (c, x, y) 7→ (c, u, v)
with u = x ⊕ y and v = y (so x = u ⊕ v). On (c, u, v), the conjugate KUr K † maps
(c, u, v) 7−→ c, Mrc u ⊕ Mrc (Nr + Ir )v, Mrc u ⊕ Mrc v .


Interleaving the 2r target bits as w = (u0 , v0 , u1 , v1 , . . . , ur−1 , vr−1 ) ∈ F2r
2 , the linear action on w
is given by the 2r × 2r binary matrix B0 when c = 0 and B1 when c = 1, where
!

B0 =
b

Ir Nr + Ir
,
Ir
Ir

B1 =
b

Mr Mr (Nr + Ir )
Mr
Mr

!

in the interleaved indexing (2i ↔ ui , 2i + 1 ↔ vi ). Because Mr and Nr are lower-unitriangular,
Nr + Ir is strictly lower-triangular ((Nr + Ir )i,j = 0 for all i ≤ j), and therefore Mr (Nr + Ir ) is
also strictly lower-triangular. Checking the four parity pairs (a, b) ∈ {0, . . . , 2r − 1}2 :
• On the diagonal a = b: (Bc )2i,2i = (Bc )2i+1,2i+1 = (Mrc )i,i = 1.
• Above the diagonal a < b: for (2i, 2j), (2i+1, 2j), or (2i+1, 2j +1), a < b forces i < j, where
(Mrc )i,j = 0; for (2i, 2j + 1), 2i < 2j + 1 is equivalent to i ≤ j, where (Mrc (Nr + Ir ))i,j = 0.
Hence BOTH B0 and B1 are lower-unitriangular in GL(2r, F2 ) (formally verified for all r in Lean 4
as interleavedBlock0_lowerUnitri and interleavedBlock1_lowerUnitri). Consequently,
in the qubit ordering (q0 , c, u0 , v0 , . . . , ur−1 , vr−1 ), the controlled operator (I ⊗ K)CUr (I ⊗ K)†
P
fixes q0 and c, and maps each bit wa to wa ⊕ q0 · b<a (Bc )a,b wb , which depends strictly on earlier
bits. Therefore (I ⊗ K)CUr (I ⊗ K)† lies in the Sylow 2-subgroup G2r+2 . By Theorem 1.5(a)
(proved independently in Section 6) and Clifford conjugation invariance, CUr ∈ C∞ (2r + 2)
unconditionally.
For the lower bound, conjugate X0 twice by CUr (via (9) and (13)):
conj X0

conj X0

CUr −−−−−→ Ω(Ur ) −−−−−→ Ω(Ur2 ).
By Lemma 2.2(a), ℓ2r+2 (Ω(Ur2 )) ≥ ℓ2r+1 (Ur2 ) ≥ s + 1 (notice this lower bound relies only on
Proposition 2.3, independently of [10]), whence
ℓ2r+2 (CUr ) ≥ 2 + ℓ2r+2 (Ω(Ur2 )) ≥ s + 3 = ⌈log2 r⌉ + 3.
Part (d): For m = 2, Ur,2 = Ur already satisfies all claims (as C3 ⊆ Ck for k ≥ 3). For
m+1
m ≥ 3, set Ur,m := eiπ/2
Ur . Since k ≥ 3 ≥ 2, C3 (2r + 1) is global-phase invariant, so
Ur,m ∈ C3 (2r + 1) ⊆ Ck (2r + 1). Because m ≥ 3, both 2m and 2m−1 are multiples of 4, so
m
m−1
Ur2 = Ur2
= I; thus
m

2
Ur,m
= eiπ/2 I = iI ∈ P2r+1 ,

m−1

2
Ur,m

= eiπ/4 I ∈
/ P2r+1 ,

proving m(Ur,m ) = m. Since CUr ∈ C∞ (2r + 2), Lemma 2.4(b) yields CUr,m ∈ C∞ (2r +
2) unconditionally. Finally, Proposition 2.3 gives ℓ2r+2 (CUr,m ) ≥ m + 2, while double X0 2 ) = Ω(eiπ/2m U 2 ), so Lemma 2.2 and global-phase invariance of ℓ
conjugation yields Ω(Ur,m
2r+1
r
m
(since ℓ2r+1 (Ur2 ) = s + 1 ≥ 3 ≥ 2) give ℓ2r+2 (CUr,m ) ≥ 2 + ℓ2r+1 (eiπ/2 Ur2 ) = ⌈log2 r⌉ + 3.
Proof of Theorem 1.3. If m = 0, Theorem 1.1(a) gives L(n, k, 0) = 2 for all n ≥ 1, k ≥ 2. If
m = 1, Theorem 1.1(b)–(c) gives L(n, k, 1) = k + 1 for all n ≥ 1, k ≥ 2. If k = 2 and m ≥ 1, [10]
m+1
(and Proposition 2.3, realized by eiπ/2
In ) gives L(n, 2, m) = m + 2 for all n ≥ 1. Conversely, if
k ≥ 3 and m ≥ 2, then for every n ≥ 7 we may take r := ⌊(n − 1)/2⌋ ≥ 3 and pad Ur,m ⊗ In−(2r+1)
from Theorem 1.2(d) to obtain L(n, k, m) ≥ max(⌈log2 r⌉ + 3, m + 2) → ∞ as n → ∞.
13


5

Single-Qubit Ceiling and Two-Qubit Separation: Proof of
Theorem 1.4

5.1

The Cyclotomic Norm Obstruction on One Qubit

Before proving Theorem 1.4(a), we isolate the number-theoretic obstruction ruling out finite-order
non-axis-fixing gates in Ck (1) for k ≥ 3.
Lemma 5.1 (Cyclotomic Norm Obstruction). Let k ≥ 3 and let a ∈ Z be odd. Define D :=
k
k
diag(e−iπa/2 , eiπa/2 ) ∈ Ck (1) ∩ SU (2), and let C ∈ C2 (1) ∩ SU (2) satisfy CZC † ∈ {±X, ±Y }.
Then CD has infinite projective order; in particular, m(eiθ CD) = ∞ for every θ ∈ R.
Proof. Because C ∈ C2 (1) ∩ SU (2) maps Z to ±X
√ or ±Y , its columns are eigenvectors of ±X
or ±Y , so its diagonal entries have modulus 1/ 2. Let Stab2O ({±Z}) denote the 16-element
subgroup of 2O := C2 (1) ∩ SU (2) fixing {±Z} under conjugation; every element of Stab2O ({±Z})
is diagonal or anti-diagonal
with nonzero entries in ⟨eiπ/4 ⟩ (generated by e−iπ/4 S and iX).

i
1
1
Since iH = √2 1 −1 maps Z 7→ X and (e−iπ/4 S)(iH) maps Z 7→ Y , the 32 elements of 2O
mapping Z 7→ {±X, ±Y } form the two left cosets {I2 , e−iπ/4 S}(iH) Stab2O ({±Z}). Multiplying
any matrix in {iH, (e−iπ/4 S)(iH)} on the right by a diagonal or anti-diagonal matrix with
entries in ⟨eiπ/4 ⟩ permutes and rescales columns by powers of eiπ/4 , so every entry of C has the
form √12 eiπr/4 (r ∈ Z). Because C ∈ SU (2), its diagonal entries are conjugates √12 e±iπr/4 , and
computing the trace gives
 √
1 
πb
k−2
k
k−2
k
t := Tr(CD) = √ eiπ(r·2 −a)/2 + e−iπ(r·2 −a)/2 = 2 cos k ,
2
2


where b := a − r · 2k−2 is odd (as k ≥ 3 implies 2k−2 is even while a is odd).
Suppose for contradiction that CD had finite projective order, i.e., (CD)N = βI2 for some
N ≥ 1. Taking determinants gives β 2 = 1, so (CD)2N = I2 . Thus both eigenvalues λ, λ−1
of CD ∈ SU (2) are roots of unity, which forces t = λ + λ−1 to be an algebraic integer. Let
k−1
k
η := eiπb/2
= e2πib/2 , a primitive 2k -th root of unity, and set K := Q(η) (of degree [K : Q] =
φ(2k ) = 2k−1 ) and K + := Q(η + η −1 ) (the maximal real subfield, of degree [K + : Q] = 2k−2 ).
Then


2(t − 1) = 2 2 cos
2

2


πb
2k


πb
− 1 = 2 cos k−1
2


= η + η −1 = η −1 (1 + η 2 ) ∈ K + .
k−2

If t is an algebraic integer, then t2 −1 ∈ OK + , so NK + /Q (2) = 22
must divide NK + /Q (η+η −1 ) in
k−2
Z. However, η 2 is a primitive 2k−1 -th root of unity with minimal polynomial Φ2k−1 (x) = x2 + 1
over Q. Letting F := Q(η 2 ) (so [K : F ] = 2 and [F : Q] = 2k−2 is even since k ≥ 3), we have
NK/Q (η −1 ) = 1 and
k−2

NF/Q (1 + η 2 ) = (−1)2

k−2

Φ2k−1 (−1) = (−1)2

2

+ 1 = 2,

2

whence NK + /Q (η+η −1 ) = NK/Q (η −1 (1+η 2 )) = NF/Q (1+η 2 ) = 4, and therefore |NK + /Q (η+
k−2
η −1 )| = 2. Because k ≥ 3, we have NK + /Q (2) = 22
≥ 4 > 2, contradicting divisibility. Thus
m
m+2
2
CD has infinite projective order, and U
∈ P1 (which would imply (CD)2
= ±I2 ) is
impossible.

5.2

Proof of Theorem 1.4

Proof of Theorem 1.4. Part (a): We first prove the upper bound L(1, k, m) ≤ max(k + 1, m + 2)
by induction on k ≥ 2.
14


For the base case k = 2, let U ∈ C2 (1) with m(U ) = m ≥ 1. Write U = eiθ G with G ∈
C2 (1) ∩ SU (2). In the projective quotient C2 (1)/U (1) ∼
= S4 , the normal subgroup P1 /U (1) ∼
= V4
∼
has quotient S4 /V4 = S3 . The only elements of S3 of 2-power order have order 1 or 2, so
m(U ) < ∞ forces G2 = γP0 for some γ ∈ U (1) and P0 ∈ {I, X, Y, Z}. Taking determinants gives
1 = det(G2 ) = γ 2 det(P0 ) = ±γ 2 , so γ ∈ {±1, ±i} and therefore G2 ∈ P1 under the discrete
m−1
m
∈ P1 ;
convention. By Theorem 1.1(b), C(G) ∈ C3 (2). Since m ≥ 1, 2m is even, so G2 = (G2 )2
m
m
m
m
combined with U 2 = ei2 θ G2 ∈ P1 , this forces ei2 θ ∈ {±1, ±i}, i.e., θ = πb/2m+1 for some
m+1
b ∈ Z. By Lemma 2.4(b), CU = C(eiπb/2
G) ∈ Cmax(3,m+2) (2) = Cmax(k+1,m+2) (2).
For k ≥ 3, assume the bound holds for k − 1, and let U ∈ Ck (1) with m(U ) = m ≥ 1. By
the single-qubit semi-Clifford theorem [2], U = eiθ C1 DC2 with C1 , C2 ∈ C2 (1) ∩ SU (2) and
k
k
D = diag(e−iπa/2 , eiπa/2 ) (a ∈ Z). Conjugating U by C2 ∈ C2 (1) preserves ℓ1 , m, and ℓ2 (CU )
(via I ⊗ C2 ∈ C2 (2)), so we may assume U = eiθ CD with C ∈ C2 (1) ∩ SU (2). If a is even, then
U ∈ Ck−1 (1) and the induction hypothesis gives ℓ2 (CU ) ≤ max(k, m + 2) ≤ max(k + 1, m + 2).
Assume therefore that a is odd. By Lemma 5.1, CZC † ∈
/ {±X, ±Y }, leaving two cases:
• CZC † = +Z (C diagonal): Then U = diag(eiϕ0 , eiϕ1 ) is diagonal, and its 2m -th power
m
m
m
m
diag(ei2 ϕ0 , ei2 ϕ1 ) lies in P1 . Hence both ei2 ϕ0 and ei2 ϕ1 lie in {±1, ±i}, giving ϕ0 =
πb0 /2m+1 (b0 ∈ Z). Since U ∈ Ck (1) is diagonal, its relative phase satisfies ϕ1 −ϕ0 = πc/2k−1
(c ∈ Z). Factoring
k−1

CU = P (πb0 /2m+1 ) ⊗ I1 · C diag(1, eiπc/2


) ,


the first diagonal factor lies in Dm+2 (2) and the second lies in Dk+1 (2); since DL (2) is a
group, CU ∈ Dmax(k+1,m+2) (2) ⊆ Cmax(k+1,m+2) (2).
• CZC † = −Z (C anti-diagonal): Then V := CD ∈ Ck (1) ∩ SU (2) is anti-diagonal, of the
0 β
form −β̄ 0 with |β| = 1, so V 2 = −I2 ∈ P1 . By Theorem 1.1(b), CV ∈ Ck+1 (2). Since
m

m

m−1

m

m

m ≥ 1, V 2 = (−I2 )2
∈ {±I2 }, so U 2 = ei2 θ V 2 ∈ P1 forces θ = πb/2m+1 (b ∈ Z).
m+1
Lemma 2.4(b) yields CU = C(eiπb/2
V ) ∈ Cmax(k+1,m+2) (2).
For matching attainment of max(k + 1, m + 2):
• If k ≥ m + 1 (so max(k + 1, m + 2) = k + 1): take U = Wk for m = 1 (Theorem 1.1(c)),
m+1
and U = eiπ/2
Wk for m ≥ 2. Since Wk2 = I2 and 2m−1 is even for m ≥ 2, we
m
m−1
have U 2 = iI2 ∈ P1 and U 2
= eiπ/4 I2 ∈
/ P1 , so m(U ) = m. Also U ∈ Ck (1),
and CU ∈ Cmax(k+1,m+2) (2) ⊆ C∞ (2) by the upper-bound argument (Lemma 2.4(b));
because the global phase cancels in CU (I ⊗ X)(CU )† = CWk (I ⊗ X)(CWk )† , the proof of
Theorem 1.1(c) gives ℓ2 (CU ) ≥ k + 1.
m+1

• If m ≥ k (so max(k + 1, m + 2) = m + 2): take U = eiπ/2
Zk ∈ Ck (1). Since m ≥ k,
m−1
m
m−1
m−1
m
2
2
2
iπ/4
2
Zk
∈ {I2 , Z} and Zk = I2 , so U
=e
Zk
∈
/ P1 while U 2 = iI2 ∈ P1 , giving
m(U ) = m. Again CU ∈ Dm+2 (2) ⊆ C∞ (2), and Proposition 2.3 yields ℓ2 (CU ) ≥ m + 2.
Hence L(1, k, m) = max(k + 1, m + 2) for all k ≥ 2, m ≥ 1.
k
Part (b): Fix k ≥ 3 and set Vek := e−iπ/2 SWAP ·(Zk ⊗ X). Since SWAP, I ⊗ X ∈ C2 (2)
and Zk ⊗ I ∈ Ck (2) \ Ck−1 (2), Clifford invariance yields ℓ2 (Vek ) = k. A direct calculation using
k−1
XZk X = eiπ/2 Zk† gives
k−1

Vek2 = e−iπ/2

(X ⊗ Zk )(Zk ⊗ X) = (X ⊗ X)(Zk ⊗ Zk† ).

Check its square: using (X ⊗ X)(Zk ⊗ Zk† )(X ⊗ X) = eiπ/2 e−iπ/2
obtain
Vek4 = (Zk† ⊗ Zk )(Zk ⊗ Zk† ) = I4 ∈ P2 .
k−1

15

k−1

(Zk† ⊗ Zk ) = Zk† ⊗ Zk , we


/ P2 and hence m(Vek ) = 2 and ℓ2 (Vek2 ) = ℓ2 (Zk ⊗ Zk† ) = k. Next,
Because k ≥ 3, Zk ∈
/ P1 , so Vek2 ∈
double X0 -conjugation on C Vek produces Ω(Vek2 ), so Lemma 2.2 yields
ℓ3 (C Vek ) ≥ 2 + ℓ2 (Vek2 ) = k + 2.
To prove the matching upper bound C Vek ∈ Ck+2 (3) (establishing both C Vek ∈ C∞ (3) and exact
equality ℓ3 (C Vek ) = k+2), we verify that C Vek (P0 ⊗Q)(C Vek )† ∈ Ck+1 (3) for every P0 ∈ {I, Z, X, Y }
and Q = Q1 ⊗ Q2 ∈ P2 :
1. P0 ∈ {I, Z}: By (7)–(8), it suffices to verify C(Q† Vek QVek† ) ∈ Ck+1 (3). Since Vek QVek† ∈
Ck−1 (2) satisfies (Vek QVek† )2 = Q2 ∈ {±I4 }, Lemma 3.1 at level k − 1 places C(Q† Vek QVek† )
in Ck (3) ⊆ Ck+1 (3).
2. P0 ∈ {X, Y }: By (9)–(10), it suffices to prove Ω(Vek Q) ∈ Ck+1 (3), i.e., that Ω(Vek Q)(P1 ⊗
R)Ω(Vek Q)† ∈ Ck (3) for every P1 ∈ {I, Z, X, Y } and R = R1 ⊗ R2 ∈ P2 :
• P1 ∈ {I, Z}: By (11)–(12), we consider diag(A, B) with A = Q† Vek† RVek Q and
k−1
k−1
B = εQ,R Vek RVek† . Using Zk XZk† = X · diag(eiπ/2 , e−iπ/2 ) and Zk Y Zk† =
k−1
k−1
Y · diag(eiπ/2 , e−iπ/2 ), direct computation gives B = PB (I ⊗ DB ) and A =
PA (DA ⊗ I) where PA , PB ∈ P2 , and each of DA , DB ∈ Diag(2) is either I2 or
k−1
k−1
diag(e±iπ/2 , e∓iπ/2 ). Thus
diag(A, B) = diag(PA , PB ) · diag(DA ⊗ I, I ⊗ DB ).
Here diag(PA , PB ) = (I ⊗ PA )C(PA† PB ) ∈ C2 (3) is Clifford. In the diagonal factor
diag(DA ⊗ I, I ⊗ DB ), the binary phase polynomial on (x0 , x1 , x2 ) has linear terms
with denominator dividing 2k−1 and quadratic terms x0 x1 , x0 x2 with denominator
1
dividing 2k−2 (coming from ± 2k−1
(1 − 2xj ) · x0 ), and no cubic term. By the Cui–
Gottesman–Krishna diagonal characterization [4], diag(DA ⊗ I, I ⊗ DB ) ∈ Dk (3), so
Lemma 2.1(a) gives diag(A, B) ∈ Ck (3).
• P1 ∈ {X, Y }: By (13)–(14), it suffices to prove Ω(Vek QRVek Q) ∈ Ck (3). Write QR =
k
P1′ ⊗ P2′ ∈ P2 . Acting twice with Vek = e−iπ/2 SWAP(Zk ⊗ X) sends qubit 1 through
k−1
XP2′ Zk and qubit 2 through Zk P1′ X. Moving Zk to the right via Zk X = eiπ/2 XZk†
and right-multiplying by Q = Q1 ⊗ Q2 yields
Vek QRVek Q = P ′ D′ ,

k−1

D′ = eiπa/2

(Zkτ1 ⊗ Zkτ2 ),

for some P ′ = P1′′ ⊗ P2′′ ∈ P2 , a ∈ Z, and τ1 , τ2 ∈ {+1, −1}. Factor
Ω(P ′ D′ ) = Ω(P ′ ) · diag D′ , P ′ (D′ )† (P ′ )† = Ω(P ′ ) · (I ⊗ D′ ) · C (D′ )† P ′ (D′ )† (P ′ )† .


Here Ω(P ′ ) ∈ P3 and I ⊗ D′ ∈ Dk (3). On computational basis states |x1 , x2 ⟩, D′ has
π
π
phase 2k−1
(a + τ1 x1 + τ2 x2 ), while P ′ (D′ )† (P ′ )† has phase − 2k−1
(a + τ1 x̃1 + τ2 x̃2 ),
′′
′′
where x̃j = xj if Pj ∈ {I, Z} and x̃j = 1 − xj if Pj ∈ {X, Y }. Hence the phase of
(D′ )† P ′ (D′ )† (P ′ )† is

π 
− k−1 2a + τ1 (x1 + x̃1 ) + τ2 (x2 + x̃2 ) .
2

Because xj + x̃j ∈ {1, 2xj } for each j ∈ {1, 2}, multiplying this phase by the control bit x0 produces only linear terms in x0 with denominator dividing 2k−1 and
quadratic terms x0 xj with denominator dividing 2k−2 , and no cubic term. By [4],
C((D′ )† P ′ (D′ )† (P ′ )† ) ∈ Dk (3), and therefore Ω(P ′ D′ ) ∈ P3 · Dk (3) ⊆ Ck (3).
Thus Ω(Vek Q) ∈ Ck+1 (3) for every Q ∈ P2 , proving C Vek ∈ Ck+2 (3) and hence ℓ3 (C Vek ) = k + 2 for
every k ≥ 3.
16


6

Sylow 2-Subgroup Hierarchy Theorem and HRT26 Resolution:
Proof of Theorem 1.5

6.1

Finite 2-Groups Containing Pn Inside C∞ (n)

We first prove the general group-theoretic inclusion underlying both Theorem 1.2(c) and Theorem 1.5(b).
Proof of Theorem 1.5(a). Let H ≤ U (2n ) be a finite 2-group with Pn ≤ H. Define the zeroindexed upper central series Z0 (H) = Z(H) and Zr+1 (H) = {g ∈ H : [g, h] ∈ Zr (H) for all h ∈
H}, where [g, h] = ghg −1 h−1 . (Compare Anderson [6], who systematically classifies finite groups
inside the qubit Clifford hierarchy via nilpotent 2-group structure.) We prove by induction on
r ≥ 0 that Zr (H) ⊆ Cr+2 (n) (formalized in Lean 4 as ucs_in_hierarchy):
• Base r = 0: Every g ∈ Z0 (H) = Z(H) commutes with every P ∈ Pn ≤ H, so gP g † = P ∈
Pn = C1 (n), hence g ∈ C2 (n).
• Step r → r + 1: Let g ∈ Zr+1 (H) and P ∈ Pn ≤ H. Then [g, P ] = (gP g † )P † ∈
Zr (H) ⊆ Cr+2 (n) by the induction hypothesis. Right multiplication by P ∈ Pn yields
gP g † = [g, P ]P ∈ Cr+2 (n) (Lemma 2.1(a)). Since this holds for every P ∈ Pn , we conclude
g ∈ Cr+3 (n).
Because every finite 2-group is nilpotent, H = Zc (H) for some finite c ≥ 0, whence H ⊆
Cc+2 (n) ⊆ C∞ (n).
n
n
Now consider Qn = {diag(ia0 , . . . , ia2n −1 ) : ax ∈ Z4 } (order 42 = 22·2 ) and the set Gn of
strictly lower-triangular Boolean bijections π : Fn2 → Fn2 of the form
π(x)i = xi ⊕ fi (x0 , . . . , xi−1 )

(0 ≤ i < n).

For any π, σ ∈ Gn , the i-th coordinate of π(σ(x)) equals xi ⊕ gi (x<i ) ⊕ fi (σ(x)<i ), which depends
i
solely on (x0 , . . . , xi−1 ), so Gn is closed under composition; since there are 22 choices for each
Q
i
2
2n −1 = 2v2 ((2n )!) ,
Boolean function fi : Fi2 → F2 , Gn is a finite subgroup of S2n of order n−1
i=0 2 = 2
i.e., a Sylow 2-subgroup of S2n . Every X-type Pauli x 7→ x ⊕ a lies in Gn (taking constant
fi ≡ ai ), every diagonal Pauli lies in Qn , and permutation matrices normalize Qn . Therefore
e n := Qn ⋊ Gn ≤ U (2n ) is a finite 2-group of order 23·2n −1 containing Pn , so G
e n ⊆ C∞ (n).
G
n+1
Finally, for any π ∈ Gn , its controlled extension ctrl(π) : F2
→ Fn+1
defined on
2
(x0 , x1 , . . . , xn ) ∈ Fn+1
by
ctrl(π)(x
,
x)
=
(x
,
x)
if
x
=
0
and
(x
,
π(x))
if
x
=
1 has co0
0
0
0
0
2
ordinates ctrl(π)(x0 , x)0 = x0 and ctrl(π)(x0 , x)i+1 = xi+1 ⊕ x0 fi (x1 , . . . , xi ) for 0 ≤ i < n
e n+1 ⊆ C∞ (n + 1),
(formally verified in Lean 4 as ctrl_isLowerTri). Thus ctrl(π) ∈ Gn+1 ⊆ G
i.e., C(Uπ ) ∈ C∞ (n + 1). In particular, every Toffoli gate TOFa,b→c with controls a, b < c updates
coordinate c by xa xb and therefore belongs to Gn ; because Gn is a subgroup, every staircase-form
Toffoli network U on n qubits (with respect to a fixed qubit ordering in which every gate’s
controls precede its target) lies in Gn , whence CU ∈ C∞ (n + 1).

6.2

Exact Identification with HRT26 and Proof of Theorem 1.5(b)

Proof of Theorem 1.5(b). Fix r ≥ 3 and n = 2r − 1, indexing the n qubits by nonempty subsets
P
S ⊆ [r] = {1, . . . , r} ordered by their integer bitmasks mask(S) = j∈S 2j−1 ∈ {1, . . . , 2r − 1}.
L
Let Rr := F2 [t1 , . . . , tr ]/(t21 , . . . , t2r ) with maximal ideal mr = ∅̸=S⊆[r] F2 tS . Identifying u ∈ Fn2
P
with u(t) = S̸=∅ uS tS ∈ mr , the map πr of (5) is πr (u) = u + γ2 (u), where
γ2 (u) :=

X
A,B̸=∅, A∩B=∅
A<lex B

17

uA uB tA∪B .


Step 1: Lower-triangularity (πr , πr−1 ∈ Gn ) and exact identity UrDP = UrHRT . For every nonempty
S ⊆ [r] and every partition A ⊔ B = S with A, B ̸= ∅, we have mask(A) + mask(B) = mask(S)
with both summands positive, so mask(A) < mask(S) and mask(B) < mask(S) (formalized in
Lean 4 as dpPi_strictly_lower_triangular). Hence πr ∈ Gn , and since Gn is a finite group,
πr−1 ∈ Gn as well.
We now verify that UrDP = Uπr−1 coincides gate-for-gate with the He–Robitaille–Tan gate
UrHRT of [8, Proposition 5.2], defined as the staircase-form product of Toffoli gates TOFA,B→A⊔B
over all disjoint nonempty pairs A <lex B applied in nondecreasing order of target cardinality
|A ⊔ B|. Let u ∈ Fn2 be the output of UrHRT on input y ∈ Fn2 . For |S| = 1, no Toffoli targets S, so
uS = yS = πr (u)S . At stage |S| = m ≥ 2, every proper subset A, B ⊊ S has cardinality strictly
smaller than m and thus already holds its final output value uA , uB before any gate targeting
S acts; the commuting Toffoli gates TOFA,B→S (A ⊔ B = S, A <lex B) therefore update bit S
from yS to
uS = yS ⊕

M

uA uB ⇐⇒ yS = uS ⊕

A⊔B=S
A,B̸=∅, A<lex B

uA uB = πr (u)S .

M
A⊔B=S
A,B̸=∅, A<lex B

Thus πr (u) = y, i.e., u = πr−1 (y) for every y ∈ Fn2 , proving UrHRT = Uπr−1 = UrDP identically.
(We also note that the conclusion of Theorem 1.5(b) is completely robust to circuit-composition
orientation: both πr and πr−1 lie in Gn , so C(Uπ ) ∈ C∞ (2r ) holds for either orientation, and the
diagonal phase polynomial F (x0 , y) in Step 4 is symmetric under πr ↔ πr−1 up to x0 7→ 1 ⊕ x0 ,
so ℓ2r (C(Uπ )) ≥ r + 3 holds for both Uπr−1 and Uπr .)
Step 2: Exact affine differential and UrHRT ∈ C3 (n). First note two elementary identities in
Rr :
(i) For any a, b ∈ mr , γ2 (a + b) = γ2 (a) + γ2 (b) + ab. Indeed, for each S, the cross-terms in
P
A⊔B=S, A<B (aA + bA )(aB + bB ) sum to
X

(aA bB + bA aB ) =

A⊔B=S, A<B

X

aA bB = (ab)S .

A⊔B=S, A,B̸=∅

(ii) For any u ∈ mr , u2 = 0 in Rr (since char(F2 ) = 2 cancels cross-terms and t2S = 0 for
S ̸= ∅). Moreover, for any nonempty T ⊆ [r], γ2 (tT (1 + u)) = 0 because every monomial in
tT (1 + u) is divisible by tT , so no two monomials have disjoint supports.
For each nonempty T ⊆ [r], define the invertible affine-linear bijection MT : mr → mr by
MT (u) := (1 + tT )(1 + u) − 1 = u + tT (1 + u). Applying (i) and (ii),
πr (MT (u)) = u + tT + tT u + γ2 (u) + γ2 (tT (1 + u)) + u · tT (1 + u) = u + γ2 (u) + tT = πr (u) ⊕ eT .
Therefore UrHRT = Uπr−1 conjugates every X-generator XT to the affine-linear (CNOT + X)
Clifford gate UMT ∈ C2 (n):
UrHRT XT (UrHRT )† |u⟩ = |πr−1 (πr (u) ⊕ eT )⟩ = |MT (u)⟩.
Likewise, UrHRT ZS (UrHRT )† |u⟩ = (−1)πr (u)S |u⟩. Because πr (u)S has Boolean degree at most 2,
this diagonal operator is a Clifford gate in D2 (n) ⊆ C2 (n). Since C2 (n) is a group and UrHRT
conjugates every generator of Pn into C2 (n), we obtain UrHRT ∈ C3 (n) for every r ≥ 1.
Step 3: Exact top Boolean degree r and ℓn ((UrHRT )† ) ≥ r + 1. First, we prove the upper bound
deg((πr−1 (y))S ) ≤ |S| for every nonempty S ⊆ [r] by induction on |S|: for |S| = 1, uS = yS has
L
degree 1; for |S| ≥ 2, the recurrence uS = yS ⊕ A⊔B=S, A<B uA uB expresses uS as yS (degree
1 ≤ |S|) plus products uA uB of degree at most |A| + |B| = |S|. Hence deg((πr−1 (y))[r] ) ≤ r.

18


For the matching lower bound, restrict y ∈ Fn2 to the r singleton coordinates y{1} , . . . , y{r} ∈ F2
by setting yS = 0 for all |S| ≥ 2, and solve πr (u) = y recursively by |S|. We claim that on this
restriction,
Y
uS =
y{j}
for every nonempty S ⊆ [r].
(16)
j∈S

For |S| = 1, u{j} = y{j} immediately. For |S| = m ≥ 2, since yS = 0, the induction hypothesis
gives


uS =

M
A⊔B=S
A,B̸=∅, A<lex B

X m
1 m−1
uA uB = 
2 j=1 j

= (2m−1 − 1) mod 2

Y



!

y{j} =

j∈S

Y

mod 2

Y

y{j}

j∈S

y{j} ,

j∈S

because 2m−1 − 1 is odd for every m ≥ 2. In particular, (πr−1 (y))[r] contains the degree-r
monomial y{1} y{2} · · · y{r} with coefficient 1 (mod 2), so deg((πr−1 (y))[r] ) = r exactly. Hence the
−1

diagonal gate Dr := (UrHRT )† Z[r] UrHRT = diag((−1)(πr (y))[r] ) has exact level ℓn (Dr ) = r, and
therefore ℓn ((UrHRT )† ) ≥ r + 1.
Step 4: Unconditional C∞ membership and ℓn+1 (C(UrHRT )) ≥ r + 3. Because πr−1 ∈ Gn ,
Theorem 1.5(a) yields C(UrHRT ) ∈ C∞ (n + 1) = C∞ (2r ) unconditionally. For the level lower
bound, consider


W := Ω(UrHRT )(I ⊗ Z[r] )Ω(UrHRT )† = diag (UrHRT )† Z[r] UrHRT , UrHRT Z[r] (UrHRT )† .
On basis states |x0 , y⟩ ∈ F2 × Fn2 , W acts diagonally as (−1)F (x0 ,y) where
F (x0 , y) = (1 ⊕ x0 ) (πr−1 (y))[r] ⊕ x0 πr (y)[r] .
Restricting to singleton coordinates (yS = 0 for |S| ≥ 2), πr (y)[r] = 0 because |[r]| = r ≥ 3
has no partition into two singletons, whereas (πr−1 (y))[r] = y{1} · · · y{r} by (16). Thus F (x0 , y)
restricts to (1 ⊕ x0 )y{1} · · · y{r} , which has exact Boolean degree r + 1. By the diagonal Cliffordhierarchy theorem [4], ℓn+1 (W ) ≥ r + 1. Since W = Ω(UrHRT )(I ⊗ Z[r] )Ω(UrHRT )† and Ω(UrHRT ) =
C(UrHRT )X0 C(UrHRT )† , two applications of the definition of Ck yield
ℓ2r C(UrHRT ) ≥ 1 + ℓ2r Ω(UrHRT ) ≥ 2 + ℓ2r (W ) ≥ r + 3.


7


Formal Verification, Exact Computation, and Open Directions

Our analytical proofs are complemented by a three-tier independent verification architecture
available in the companion MIT-licensed repository https://github.com/lluiseriksson/
clifford-controlled-jump-transition. We delineate precisely what each tier proves or
verifies.

7.1

Tier 1: Lean 4.36.0 Pure-Init Formalization (87 Public Theorems)

The Lean 4 library under lean/CliffordJump/ compiles under Lean 4.36.0 with lake build
–wfail, zero external dependencies (no Mathlib), zero sorry, zero Classical.choice, and
zero native_decide. Running lake env lean CliffordJump/AuditAxioms.lean confirms
that all 24 audited principal theorems depend exclusively on the constructive core axioms
{propext, Quot.sound} (or no axioms at all). Table 2 summarizes the three modules and their
exact formal scope:
19


• AbstractHierarchy.lean (23 public theorems) proves the true upper central series inclusion Zr (H) ⊆ Cr+2 (quantifying over all h ∈ H for any subgroup H ⊇ Pn ) and checks
the recursive inductive skeletons of Lemma 3.1, Theorem 1.1(a)–(b), Lemma 2.4 (for
arbitrary integer numerator a ∈ Z), and Proposition 2.3 over an uninstantiated interface ControlledExt. Specifically, ControlledExt packages as structure fields the unitary
block-conjugation identities of Lemma 2.1(d), the concrete P0 = I / P1 = I unitary
reductions (omega_conj_iota_of_p_inv_c, omega_conj_iota_of_m1), and the dyadic
phase-squaring laws (phaseScale_ctrl_x0, phaseScale_omega_x0); those concrete matrix identities are proved analytically in Sections 2–3 and verified computationally in Tiers 2
and 3 rather than instantiated over complex matrices inside pure-Init Lean.
• DihedralJordan.lean (57 public theorems) proves the entire characteristic-2 finite-field
algebra of Lemma 4.1 and Theorem 1.2 universally for all r, s ∈ N with zero axioms beyond
{propext, Quot.sound}: Frobenius order, Pascal involutions Nr2 = Mr2 = Ir , Mr Nr = Jr ,
Mr ̸= Ir (r ≥ 3), interleaved lower-unitriangularity of B0 , B1 , dihedral conjugation law,
and gate identities Ur2 and Ur4 = I.
• DividedPower.lean (7 public theorems) proves control closure of Gn (ctrl_isLowerTri)
for all n and strict lower-triangularity of πr (dpPi_strictly_lower_triangular) for all
r, together with kernel-decide certificates for the affine differential and order 4 at r = 3
(all 128 states × 7 subsets) and top-degree monomial coefficient 1 at r = 3, 4.
Theorem 1.4 (the single-qubit cyclotomic norm obstruction and two-qubit gate Vek ), the nilpotency
of finite 2-groups, the CGK diagonal characterization, and the general-r affine differential
and degree-r proof in Theorem 1.5(b) are proved analytically in Sections 5–6 and verified
computationally by Tiers 2 and 3.
Table 2: Summary of the pure-Init Lean 4.36.0 formalization (87 public theorems, 0 warnings,
0 sorry, 0 Classical.choice).
Module

Thms Axioms

AbstractHierarchy.lean

23

DihedralJordan.lean

57

DividedPower.lean

7

7.2

Principal formalized results

propext, Quot.sound ucs_in_hierarchy (true UCS Zr (H) ⊆ Cr+2 ),
memC_zero_period, descending_commutator_step,
universal_m1_collapse, omega_phase_stability
(all a ∈ Z), ctrl_phase_stability (all a ∈ Z),
periodicity_lower_bound (conditional on
ControlledExt)
propext, Quot.sound frobenius_jordan_pow2, jordan_pow2_eq_id,
jordan_pow2_ne_id, invN_sq_eq_id,
invM_sq_eq_id, invM_mul_invN_eq_jordan,
invM_ne_id, interleavedBlock0_lowerUnitri,
interleavedBlock1_lowerUnitri,
dihedral_conj_law, gateUr_pow2,
gateUr_pow4_eq_id (universal for all r, s)
propext, Quot.sound ctrl_isLowerTri (all n),
dpPi_strictly_lower_triangular (all r),
kernel-decide certificates
dp_r3_exact_affine_diff_and_order4 (all 128
states × 7 subsets), dp_r3_top_deg3_coeff,
dp_r4_top_deg4_coeff

Tier 2 & Tier 3: Zero-Float Exact Algebra and 85-Digit Interval Audit

• Zero-float exact verification: The script scripts/verify_clifford_jump.py is audited
by scripts/ast_zero_float_audit.py with AST=(0, 0, 0) (zero floating-point literals,
20


zero float/complex calls, zero floating-point imports). It uses exact monomial root-of-unity
group arithmetic and exact F2 linear algebra to verify:
1. Theorem 1.1(c): Wk exact full-Pauli verification (ℓ1 (Wk ) = k, m(Wk ) = 1, ℓ2 (CWk ) =
k + 1) for k = 2, 3, 4, 5, 6.
2. Theorem 1.2: exact entrywise equality between the power-series and Pascal definitions
(Mr , Nr ), exact involutions and Mr Nr = Jr , Frobenius orders 2⌈log2 r⌉ , and interleaved
lower-unitriangularity across all r = 3, . . . , 33; exact permutation verification of
Ur ∈ C3 (2r + 1) \ C2 (2r + 1), Ur4 = I, m(Ur ) = 2, and the closed form of Ur2 for
r = 3, 4, 5; plus a direct 256 × 256 monomial Pauli-conjugation check at r = 3
confirming ℓ7 (U32 ) = 3 and ℓ8 (Ω(U32 )) = 3 (directly witnessing ℓ8 (CU3 ) ≥ 5).
k−2

3. Theorem 1.4(a): exact integer cyclotomic norm obstruction 22
(up to field degree 256 and N (2) = 2256 ).

∤ 2 for k = 3, . . . , 10

4. Theorem 1.4(b): exact full-Pauli verification of Vek on 2 qubits and C Vek on 3 qubits
(ℓ2 (Vek ) = ℓ2 (Vek2 ) = k, m(Vek ) = 2, ℓ3 (C Vek ) = k + 2) for k = 3, 4, 5.
5. Theorem 1.5(b): exact affine differential πr (MT (u)) = πr (u) ⊕ eT and exact HRT26
Proposition 5.2 staircase Toffoli-network match (exhaustive over all 128 states × 7
subsets for r = 3, and verified on 18 deterministic states × 4 subsets for r = 4, 5, 6),
plus exact Möbius top-degree coefficient 1 (mod 2) over all 2r singleton inputs for
r = 3, 4, 5, 6 (up to n = 63 qubits).
• 85-digit interval arithmetic (scripts/verify_mpmath_iv.py): Independent complex matrix verification using mpmath.iv at 85 decimal digits of precision (rigorous error enclosure
< 10−70 ) for unitary matrix identities of Wk (k = 2, . . . , 8), Vek (k = 3, . . . , 7), the 1-qubit
trace identity t2 − 1 = cos(π/2k−1 ) (k = 3, . . . , 8), and the 7-qubit (128 × 128) gates U3
and phase-lifted U3,3 = eiπ/16 U3 .
• Automated test suite (pytest -W error): 7/7 tests passing cleanly under GitHub Actions
CI alongside Lean 4.36.0 lake build –wfail and AuditAxioms.lean.

7.3

Scope and Open Problems

While Theorem 1.3 completely settles the boundedness question for all (k, m) (modulo the k = 2
upper bound of [10]) and Theorem 1.5(b) settles the HRT26 dichotomy, our semi-Clifford family
Ur yields logarithmic growth L(n, 3, 2) = Ω(log n) at fixed Pauli periodicity m = 2, whereas the
HRT26 family UrHRT yields ℓ2r (C(UrHRT )) ≥ log2 (n + 1) + 3 along varying periodicities m(UrHRT ).
Determining the exact value and sharp asymptotic growth rate of L(n, k, m) for fixed k ≥ 3,
m ≥ 2, and n ≥ 2 remains open:
Open Problem 7.1. What is the exact asymptotic growth rate of L(n, 3, 2) as n → ∞? Does
there exist a family Un ∈ C3 (n) with m(Un ) = 2 and CUn ∈ C∞ (n + 1) achieving polynomial
growth ℓn+1 (CUn ) = Ω(n) (for instance, via higher-degree classical permutation gates in Gn ), or
is L(n, 3, 2) = O(log n)?
A second natural question is to characterize the exact value of L(2, k, m) on two qubits
for all k ≥ 3 and m ≥ 2 (Theorem 1.4(b) shows L(2, k, 2) ≥ k + 2, whereas on one qubit
L(1, k, 2) = max(k + 1, 4)).

References
[1] D. Gottesman and I. L. Chuang, Demonstrating the viability of universal quantum computation using teleportation and single-qubit operations, Nature 402 (1999), 390–393.

21


[2] B. Zeng, X. Chen, and I. L. Chuang, Semi-Clifford operations, structure of Ck hierarchy, and
gate complexity for fault-tolerant quantum computation, Phys. Rev. A 77 (2008), 042313.
[3] S. Beigi and P. W. Shor, C3 , semi-Clifford and generalized semi-Clifford operations, Quantum
Inf. Comput. 10 (2010), 41–59.
[4] S. X. Cui, D. Gottesman, and A. Krishna, Diagonal gates in the Clifford hierarchy, Phys.
Rev. A 95 (2017), 012329.
[5] T. Pllaha, N. Rengaswamy, O. Tirkkonen, and R. Calderbank, Un-Weyl-ing the Clifford
hierarchy, Quantum 4 (2020), 370.
[6] J. T. Anderson, On groups in the qubit Clifford hierarchy, Quantum 8 (2024), 1370,
arXiv:2212.05398.
[7] J. T. Anderson and M. Weippert, Controlled gates in the Clifford hierarchy, arXiv:2410.04711
(2024; v3, 2025).
[8] Z. He, L. Robitaille, and X. Tan, Characterization of permutation gates in the third level of
the Clifford hierarchy, in 21st Conference on the Theory of Quantum Computation, Communication and Cryptography (TQC 2026), LIPIcs 389 (2026), 2:1–2:17, arXiv:2510.04993.
[9] S. Surti, L. Daguerre, and I. H. Kim, Efficient simulation of logical magic state preparation
protocols, PRX Quantum 7 (2026), 020329, arXiv:2512.23799.
[10] Y. Xu and X. Wang, Controlled jump in the Clifford hierarchy, arXiv:2602.22201 (2026).
[11] N. de Silva and O. Lautsch, The generalised semi-Clifford conjecture is false, arXiv:2609.11903
(2026).
[12] N. Guo et al., Quantum Information and Quantum Computation Open Problems (QIQCOP)
Zoo: op-e432fc5ff73e63be (Highest Clifford-hierarchy level of controlled gates with higherlevel targets), https://github.com/Naixu-Guo/quantum-open-problems (2026).

22
