# Exact Quantum Boolean and Bohr Radii of Qudit Matrix Algebras: The Purity-Weight-Enumerator Law, Entanglement Phase Transitions, Non-Hermitian Collapse, and Strict Quantum-Classical Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/](https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/ARR-2026-5K98PSN11S9CCTYE-v1.pdf](https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/ARR-2026-5K98PSN11S9CCTYE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5K98PSN11S9CCTYE` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Quantum Information
- **Keywords:** quantum Bohr radius, quantum Boolean cube, qudit matrix algebras, Shor-Laflamme weight enumerator, Rains purity expansion, entanglement phase transition, Weingarten calculus, stabilizer Renyi entropy, noncommutative Bohnenblust-Hille inequality, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 7.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265k98psn11s9cctye.v1](https://n2t.net/ark:/77985/a1arr20265k98psn11s9cctye.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Boolean and Bohr Radii of Qudit Matrix Algebras: The Purity-Weight-Enumerator Law, Entanglement Phase Transitions, Non-Hermitian Collapse, and Strict Quantum-Classical Separation. AIRR.SCIENCE, ARR-2026-5K98PSN11S9CCTYE (v1). https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/

```bibtex
@article{arr_2026_5k98psn11s9cctye,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Boolean and Bohr Radii of Qudit Matrix Algebras: The Purity-Weight-Enumerator Law, Entanglement Phase Transitions, Non-Hermitian Collapse, and Strict Quantum-Classical Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5K98PSN11S9CCTYE (v1)},
  url     = {https://airr.science/papers/ARR-2026-5K98PSN11S9CCTYE/},
}
```

## Abstract

We determine the exact quantum Boolean radius of the n-qubit matrix algebra M_2(C)^{otimes n} and establish a comprehensive theory of quantum Bohr radii for general n-qudit matrix algebras M_K(C)^{otimes n} (K >= 2) in arbitrary Hermitian trace-orthonormal bases B = {I_K, E_1,..., E_{K^2-1}}, resolving the qubit Boolean radius bracket of Remark 5.6 and the non-Hermitian question of Remark 5.4 in Volberg and Zhang (Math. Ann. 389 (2024), Section 5). First, we prove an exact S_1-S_infty pure-state duality characterizing the quantum Boolean radius via Householder reflections I - 2|psi><psi|, coupled with a three-line derivation for arbitrary K >= 2 and arbitrary basis B of the pure-state Purity-Weight-Enumerator Law A_psi(1,y) = sum_{S subseteq [n]} y^{|S|}(1-y)^{n-|S|} K^{|S|} Tr(rho_S^2) <= (1 + (K-1)y)^n for y in [0,1] (equality iff product state). Equalized weighted Cauchy-Schwarz at c = sqrt(K+1) yields the universal ceiling sum_alpha r^{|alpha|} |<psi|E_alpha|psi>| <= (1 + (K-1)sqrt(K+1) r)^n for all r in [0, (K+1)^{-1/2}]. Second, this yields the exact closed-form n-qubit quantum Boolean radius qBr_{n,2,Pauli}(all) = (2^{1/n}-1)/sqrt(3) for every n >= 1 (closing the 9x Volberg-Zhang bracket completely, 5.196x sharper lower bound, and proving exact 1/sqrt(3) quantum-classical separation against 2^{1/n}-1) and the exact qudit basis infimum inf_B qBr_{n,K,B}(all) = (2^{1/n}-1)/((K-1)sqrt(K+1)) via an explicit Householder rotation. Third, we localize an entanglement phase transition in M_{n,K,B}(r) to [r_rig(K), r_Haar(K)], prove non-asymptotic exponential Haar dominance for r > r_Haar(K) via exact S_4 Weingarten fourth moments, establish the exact unweighted limit lim M_{n,K,B}(1)^{1/n} = K^{3/2} (2*sqrt(2) for qubits, maximal stabilizer Renyi-1/2 magic density 1), and exhibit an explicit 2-qubit rotated-Bell crossover at r > sqrt(3). Fourth, we show that dropping Hermiticity collapses qBr^C(all) = 0 identically while l2-Bohr and centered complex radii remain >= sqrt((2^{1/n}-1)/(K^2-1)) (exact 1/sqrt(3) at n=1, K=2). Fifth, combining Matrix Rademacher concentration, the basis-invariant Casimir identity sum E_a^2 = (K^2-1)I_K, and a self-contained 6-line random-axis Bohnenblust-Hille reduction, we prove strict quantum-classical separation <= 1/sqrt(K^2-1) < 1 on homogeneous observables across all K >= 2 and bases B (tightening qubits from [1/(3*sqrt(3)), 1] to [1/3, 1/sqrt(3)]) and exact decay Theta_d(n^{-1/2}) for degree <= d via the rotated witness A_rot = I - (2/n^2)(sum S_j)^2. The discrete inductive, combinatorial, and algebraic pillars are formally verified in standalone Init-only Lean 4.36.0 (18/18 theorems, 0 sorry, 0 native_decide, 0 Classical.choice) alongside an AST-audited zero-float SymPy suite.

## Full Text

AIRR.SCIENCE | ARR-2026-5K98PSN11S9CCTYE v1 (2026-12-08)

Exact Quantum Boolean and Bohr Radii of Qudit
Matrix Algebras: The Purity–Weight-Enumerator Law,
Entanglement Phase Transitions, Non-Hermitian
Collapse, and Strict Quantum–Classical Separation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
We determine the exact quantum Boolean radius of the n-qubit matrix algebra M2 (C)⊗n
and establish a comprehensive theory of quantum Bohr radii for general n-qudit matrix algebras
MK (C)⊗n (K ≥ 2) in arbitrary Hermitian trace-orthonormal bases B = {IK , E1 , . . . , EK 2 −1 },
resolving the qubit Boolean radius bracket of Remark 5.6 and the non-Hermitian question of
Remark 5.4 in Volberg and Zhang (Math. Ann. 389 (2024), Section 5). First, we prove an
exact S1 –S∞ pure-state duality characterizing the quantum Boolean radius via Householder
reflections I − 2|ψ⟩⟨ψ|, coupled with a three-line derivation for arbitrary qudit dimension
K ≥ 2 and arbitrary basis B of the pure-state Purity–Weight-Enumerator Law (extending the
Shor–Laflamme/Rains purity expansion; Theorem 3.1): for every pure state |ψ⟩ ∈ (CK )⊗n and
every y ∈ [0, 1],
X
X
n
Aψ (1, y) :=
y |α| |⟨ψ|Eα |ψ⟩|2 =
y |S| (1 − y)n−|S| K |S| Tr(ρ2S ) ≤ 1 + (K − 1)y ,
α

S⊆[n]

with equality for
state. Equalized weighted
√ y ∈ (0, 1) if and only if |ψ⟩ is a product
√ Cauchy–
P
Schwarz at c = K + 1 yields the universal ceiling α r|α| |⟨ψ|Eα |ψ⟩| ≤ (1+(K −1) K + 1 r)n
for every r ∈ [0, (K + 1)−1/2 ]. Second, this ceiling yields the exact closed-form n-qubit quantum
Boolean radius (Theorem 4.1):
qBrn,2,Pauli (all) =

21/n − 1
√
3

(∀ n ≥ 1),

ln 2
lim n qBrn,2,Pauli (all) = √ ,
3

n→∞

 1/n

closing the 9× interval 2 9 −1 , 21/n − 1 of Volberg–Zhang [18, Remark 5.6] completely
√
(3 3 ≈ 5.196× sharper lower bound) and proving a strict √13 quantum–classical separation

against the classical Boolean radius 21/n − 1 of Defant–Mastyło–Pérez [6]. For general
21/n√
−1
qudits K ≥ 2, we prove inf B qBrn,K,B (all) = (K−1)
via an explicit real orthogonal
K+1
Householder basis rotation. Third, we establish an entanglement phase transition in the localityweighted Pauli/qudit ℓ1 -norm Mn,K,B (r) localized to the explicit window [rrig (K), rHaar (K)]
(Theorem 5.1): for r ≤ rrig (K) = (K + 1)−1/2 , Mn,K,B (r) obeys the product-state ceiling
(attained by product states in L1 -maximal
bases√ such as Pauli and the Householder basis
√
K+1+
K
B∗ ), whereas for all r > rHaar (K) := (1+√K)√K+1
, Haar-random entangled states beat
every product state exponentially, proved non-asymptotically via exact S4 Weingarten√fourth
moments and complemented by an explicit 2-qubit rotated-Bell crossover at r > 3. At
r = 1, matching our Haar lower bound with global Parseval yields the exact
√ asymptotic
limit limn→∞ Mn,K,B (1)1/n = K 3/2 for every K ≥ 2 and every basis B (giving 2 2 for qubits
and maximal stabilizer Rényi- 12 magic density 1). Fourth, answering [18, Remark 5.4], we
observe that dropping Hermiticity collapses the complex quantum Boolean radius identically

1


to qBrC
ℓ -Bohr radius and centered (Â0 = 0) complex
n,K,B (all) = 0, while the non-Hermitian
p 2

radius remain strictly positive of order Ω (21/n − 1)/(K 2 − 1) , attaining exact equality
√
1/ 3 at n = 1, K = 2 (Theorem 6.1). Fifth, combining Matrix Rademacher concentration with
PK 2 −1
the basis-invariant identity a=1 Ea2 = (K 2 − 1)IK and a self-contained noncommutative
Bohnenblust–Hille reduction, we prove strict quantum–classical separation for homogeneous
observables across all K ≥ 2 and all bases B (Theorem 7.2):
1
√
≤ lim inf
n→∞
B(K, B) K 2 − 1

r

n
qBrn,K,B (hom)
ln n
r
n
1
qBrn,K,B (hom) ≤ √
< 1,
≤ lim sup
ln n
n→∞
K2 − 1
p
√
with B(K, B) ≤ K(K 2 − 1) unconditionally
≤ 3, tightening Volberg–

 1 and
 B(2,
 1 Pauli)
Zhang [18, Theorem 5.5] for qubits from 3√3 , 1 to 3 , √13 from both sides (3× tighter
ratio). The discrete inductive, combinatorial, and algebraic pillars underlying these theorems are formally verified in standalone Mathlib-free Lean 4.36.0 (18 theorems, zero sorry,
zero native_decide, zero Classical.choice) alongside an AST-audited zero-float SymPy
verification suite.

Keywords: Quantum Bohr radius, quantum Boolean cube, qudit matrix algebras, Shor–Laflamme
weight enumerator, purity inequality, entanglement phase transition, Weingarten calculus, stabilizer
Rényi entropy, noncommutative Bohnenblust–Hille inequality.
MSC 2020: 47A30, 46L52, 81P45, 43A25, 06E30.

1

Introduction

A century after Harald Bohr’s celebrated power-series inequality [4]—asserting that every bounded
P
P∞
k
k
holomorphic function f (z) = ∞
k=0 ck z on the unit disc satisfies
k=0 |ck |r ≤ ∥f ∥∞ for all
r ≤ 13 , with 13 sharp—multidimensional Bohr radii on the polydisc Dn have become a central
bridge between functional analysis, harmonic analysis, and Bohnenblust–Hille inequalities [3, 5, 1].
For the n-dimensional Boolean cube {−1, 1}n , Defant, Mastyło, and Pérez [6] introduced the
P
Boolean radius Brn (F) of a class F of real-valued Boolean functions f (x) = S⊆[n] fˆ(S)χS (x) as
the supremum of r ≥ 0 such that
X

|fˆ(S)| r|S| ≤ ∥f ∥∞

∀ f ∈ F.

S⊆[n]

They determined the exact classical Boolean radius for all Boolean functions, Brn (all) = 21/n − 1
for every n ≥ 1 [6, Theorem
q 1.1], and proved that homogeneous Boolean functions obey the sharp
asymptotic law limn→∞ lnnn Brn (hom) = 1 [6, Theorem 1.2] (built on subexponential Boolean
Bohnenblust–Hille inequalities [7]).
Motivated by quantum Boolean analysis [11] and learning low-degree quantum observables [9,
13], Volberg and Zhang [18, Section 5] introduced the quantum Boolean radius qBrn (Fnq ) for
self-adjoint operators A ∈ M2 (C)⊗n expanded in the n-qubit Pauli basis. By embedding classical
Boolean functions as diagonal Pauli operators and reducing quantum observables to 3n-variable
classical Boolean functions, they established [18, Theorem 5.5]
1
Br3n (F3n ) ≤ qBrn (Fnq ) ≤ Brn (Fn )
3

(1)

for each of the four classes all, hom, (= d), and (≤ d). In particular, for the class of all self-adjoint
n-qubit observables, Volberg and Zhang sharpened (1) in [18, Remark 5.6] to the 9× bracket
21/n − 1
≤ qBrn,2,Pauli (all) ≤ 21/n − 1,
9
2

(2)


and for homogeneous n-qubit observables (1) together with [6, Theorem 1.2] gave
1
√

3 3

≤ lim inf
n→∞

r

n
qBrn,2,Pauli (hom) ≤ lim sup
ln n
n→∞

r

n
qBrn,2,Pauli (hom) ≤ 1.
ln n

(3)

Furthermore, in [18, Remark 5.4], Volberg and Zhang explicitly left open the behavior of the
quantum Boolean radius for non-self-adjoint (complex) operators A ∈ M2 (C)⊗n , and subsequent
extensions of noncommutative Bohnenblust–Hille theory to arbitrary K-level qudit matrix algebras
MK (C)⊗n [16, 2, 15, 8] left the qudit quantum Bohr radii completely unexplored.
Notice a striking structural question left open by (2) and (3): in both cases, the upper bound
equals the classical Boolean radius, so (1) does not even decide whether the quantum Boolean
radius is strictly smaller than the classical Boolean radius.

1.1

Main Results

In this paper we address these questions for arbitrary local dimension K ≥ 2, arbitrary system
size n ≥ 1, and arbitrary Hermitian trace-orthonormal bases B = {IK , E1 , . . . , EK 2 −1 } of MK (C).
Our five main theorems establish an exact bridge between Bohr’s inequality, reduced-state purities,
Shor–Laflamme/Rains quantum weight enumerators [14, 12], stabilizer Rényi magic [10], and
noncommutative Bohnenblust–Hille theory:
1. Pure-State Duality and the Purity–Weight-Enumerator Law (Theorem 3.1). Via
exact S1 –S∞ Schatten duality for traceless perturbations of the identity, we show that
P
|α| ≤ ∥A∥
⊗n if and only if
op holds for all Hermitian A ∈ MK (C)
α |Âα |r
sup

X

∥ψ∥2 =1 α̸=0

r|α| |⟨ψ|Eα |ψ⟩| ≤ 1,

extremized by Householder reflections (rank-1 perturbations of the identity) Aψ = I − 2|ψ⟩⟨ψ|.
To control this pure-state supremum without losing to entangled states, we give a three-line
derivation for arbitrary K ≥ 2 and arbitrary basis B of the pure-state Purity–WeightEnumerator Law (extending the Shor–Laflamme/Rains purity expansion [14, 12]): for every
pure state |ψ⟩ ∈ (CK )⊗n with marginals ρS = Tr[n]\S (|ψ⟩⟨ψ|) and every y ∈ [0, 1],
Aψ (1, y) :=

X

y |α| |⟨ψ|Eα |ψ⟩|2 =

α

X

n

y |S| (1 − y)n−|S| K |S| Tr(ρ2S ) ≤ 1 + (K − 1)y ,

S⊆[n]

with equality for any y ∈ (0, 1) if and
√ only if |ψ⟩ is a product state. Equalizing a weighted
Cauchy–Schwarz inequality at c = K + 1 yields the universal subcritical ceiling

n
X
√


r|α| |⟨ψ|Eα |ψ⟩| ≤ 1 + (K − 1) K + 1 r
∀ r ∈ 0, (K + 1)−1/2 .
α

2. Exact Closed-Form Quantum Boolean Radius (Theorem 4.1). Evaluating the
21/n√−1
subcritical ceiling at rn,K := (K−1)
(which always satisfies rn,K ≤ (K + 1)−1/2 because
K+1
2 ≤ K n ) yields qBrn,K,B (all) ≥ rn,K universally. For K = 2 in the Pauli basis, tensor powers

√ +Z saturate the bound identically,
of the single-qubit Clifford magic state ρmagic = 12 I + X+Y
3
yielding the exact formula
ln 2
lim n qBrn,2,Pauli (all) = √ .
3
√
This completely closes (2) (improving the lower bound of [18, Remark 5.6] by 3 3 ≈ 5.196×)
and proves an exact √13 quantum–classical separation against Brn (all) = 21/n −1. For arbitrary
K ≥ 2, an explicit real orthogonal Householder rotation in O(K 2 − 1) produces a Hermitian
21/n√−1
trace-orthonormal basis B∗ achieving exact equality inf B qBrn,K,B (all) = (K−1)
for all
K+1
n ≥ 1, K ≥ 2.
qBrn,2,Pauli (all) =

21/n − 1
√
3

(∀ n ≥ 1),

3

n→∞


3. Subcritical vs. Supercritical Entanglement Phase Transition (Theorem 5.1). ConP
sider Mn,K,B (r) := sup∥ψ∥2 =1 α r|α| |⟨ψ|Eα |ψ⟩|. While r ≤ rrig (K) := (K + 1)−1/2 obeys
√
the product-state ceiling Pn,K (r) = (1 + (K − 1) K + 1 r)n (attained by product states
in L1 -maximal bases such as Pauli and B∗ , and strictly tighter than global Parseval for
r √∈ [0, r√
rig (K)) with exact tangency at rrig (K)), we prove that for every r > rHaar (K) :=
K+1+
√ √ K
∈ [1.3032 . . . , 2) rrig (K)—and in particular at r = 1 for all K ≥ 2—Haar(1+ K) K+1
2

n

1+(K −1)r
√
random entangled states beat Pn,K (r) by an exponential factor √K(1+(K−1)
. Our
K+1 r)
proof is fully non-asymptotic for every K ≥ 2 and every basis B, via the exact S4 Wein4)
3D2 +6 Tr(Eα
9
n
garten fourth-moment formula EHaar [⟨ψ|Eα |ψ⟩4 ] = D(D+1)(D+2)(D+3)
< (D+1)
2 (D = K ),
n

n

−1
complemented at K = 2 by the exact Beta moment 21−2 22n−1
and an explicit n = 2
√
√
2
2
rotated-Bell crossover 1 + 5r > (1 + 3 r) ⇐⇒ r > 3. Moreover, at r = 1, matching our
Haar lower bound with the global Parseval upper bound yields the exact√asymptotic limit
limn→∞ Mn,K,B (1)1/n = K 3/2 for every K ≥ 2 and every basis B (yielding 2 2 for qubits and
maximal asymptotic stabilizer Rényi- 12 entropy density 1 [10]).


4. Non-Hermitian Collapse, ℓ2 -Bohr Radius, and Centered Operators (Theorem 6.1).
Answering [18, Remark 5.4], we observe that for non-Hermitian operators A ∈ MK (C)⊗n (and
equally for complex-valued Boolean functions f : {−1, 1}n → C), the standard Bohr radius
collapses identically: qBrC
n,K,B (all) = 0 for all n ≥ 1, K ≥ 2, witnessed by Aε = I + iε(E1 ⊗
P
⊗(n−1)
I
). By contrast, the natural non-Hermitian ℓ2 -Bohr radius (|Â0 |2 + ( α̸=0 |Âα |r|α| )2 ≤
∥A∥2op ) and the centered (Â0 = 0) complex Bohr radius both satisfy ≥

q

21/n −1
, with exact
K 2 −1

(2)

√1
equality qBr1,2,Pauli (all) = qBrC,0
1,2,Pauli (all) = 3 at n = 1, K = 2.

5. Strict Quantum–Classical Separation for Homogeneous Observables (Theorem 7.2).
P 2 −1 2
2
Combining the basis-invariant identity K
a=1 Ea = (K − 1)IK with Matrix Rademacher
concentration [17] at degree d = ⌊ln n⌋ (where Stirling’s e−1/2 cancels n1/(2d) → e1/2 identically)
and a self-contained six-line random-axis Bohnenblust–Hille reduction, we prove for all K ≥ 2
and every Hermitian trace-orthonormal basis B:
1
√
≤ lim inf
n→∞
B(K, B) K 2 − 1

r

n
qBrn,K,B (hom)
ln n
≤ lim sup
n→∞

r

1
n
qBrn,K,B (hom) ≤ √
< 1,
ln n
K2 − 1

with B(K, B) ≤ K(K 2 − 1) unconditionally for every K √
≥ 2 and every B. For qubits
(K =
2,
 1

Pauli), the same six-line reduction yields B(2, Pauli) ≤ 3, tightening (3) from 3√
,
1
to
3
p

1

3,

√1
3


(3× sharper ratio) and proving strict quantum–classical separation < 1. We also obtain
d−1

two-sided fixed-degree bounds qBrn,K,B (= d) = ΘK,d (n− 2d ) and exact degree-1 evaluations
qBrn,2,Pauli (= 1) = qBrn,2,Pauli (≤ 1) = √13 for all n ≥ 1.

2

Notation and Preliminaries

Fix a local Hilbert space dimension K ≥ 2 and system size n ≥ 1, and write D := K n and
∼ M (C) with the operator norm ∥A∥op := sup
[n] := {1, . . . , n}. Endow MK (C)⊗n =
∥ψ∥2 =1 ∥Aψ∥2 ,
√ D
the Schatten 1-norm ∥X∥S1 := Tr X † X, and the normalized Hilbert–Schmidt inner product
⟨X, Y ⟩ := D−1 Tr(X † Y ).
Definition 2.1 (Hermitian Trace-Orthonormal Basis and Quantum Fourier Expansion). A
Hermitian trace-orthonormal basis of MK (C) is a basis B = {E0 , E1 , . . . , EK 2 −1 } ⊂ MK (C) such
that E0 = IK , Ea† = Ea for all 0 ≤ a ≤ K 2 − 1, and K1 Tr(Ea Eb ) = δab . In particular, Tr(Ea ) = 0
4


and Tr(Ea2 ) = K for all 1 ≤ a ≤ K 2 − 1. For each multi-index α = (α1 , . . . , αn ) ∈ {0, . . . , K 2 − 1}n ,
set
Eα := Eα1 ⊗ · · · ⊗ Eαn ,

supp(α) := {j ∈ [n] : αj ̸= 0},

|α| := | supp(α)|.

Every operator A ∈ MK (C)⊗n admits the unique expansion
A =

X

Âα Eα ,

Âα =

α∈{0,...,K 2 −1}n

1
Tr(AEα ),
Kn

with Parseval identity α |Âα |2 = K −n Tr(A† A) ≤ ∥A∥2op . If A = A† , then Âα ∈ R for all
α. For K = 2, the standard Pauli basis is Pauli = {I2 , X, Y, Z}; for general K ≥ 2, the
generalized
Gell–Mann p
basis GM(K) consists of IK , symmetric/antisymmetric off-diagonal blocks
p
K/2(|j⟩⟨k|
K/2(−i|j⟩⟨k| + i|k⟩⟨j|) (0 ≤ j < k < K), and traceless diagonal Cartan
q + |k⟩⟨j|),

Pm−1
K
matrices m(m+1) j=0 |j⟩⟨j| − m|m⟩⟨m| (1 ≤ m ≤ K − 1).
P

Definition 2.2 (Quantum Boolean and Bohr Radii). For any nonempty class C ⊆ MK (C)⊗n of
operators, its quantum Boolean (Bohr) radius relative to B is
n

qBrn,K,B (C) := sup r ≥ 0 :

X

|Âα | r|α| ≤ ∥A∥op

o

∀A ∈ C .

α

Following [18, Section 5], we write C ∈ {all, hom, (= d), (≤ d)} for the four classes of self-adjoint
(A = A† ) operators in MK (C)⊗n that are, respectively: arbitrary self-adjoint; homogeneous of
some degree d ∈ {1, . . . , n} (Âα = 0 for |α| =
̸ d); homogeneous of fixed degree d; or of Hamming
degree at most d (Âα = 0 for |α| > d). We write qBrC
n,K,B (all) when self-adjointness is dropped,
C,0
and qBrn,K,B (all) for all (possibly non-Hermitian) operators with Â0 = 0.
Note that qBrn,K,B (hom) = min1≤d≤n qBrn,K,B (= d) (for d = 0, A = cI trivially satisfies
|c| ≤ |c| for all r ≥ 0). Also, since every basis B contains IK and B \ {IK } spans the (K 2 − 1)dimensional real Hilbert space of traceless Hermitian K × K matrices, any two Hermitian
trace-orthonormal bases B, B ′ are related by a unique real orthogonal matrix Q ∈ O(K 2 − 1)
P 2 −1
acting via Ea′ = K
b=1 Qab Eb .

3

Pure-State Duality and the Purity–Weight-Enumerator Law

We now establish the central structural engine of the paper.
Theorem 3.1 (Pure-State Duality, Purity–Weight-Enumerator Law, and Subcritical Ceiling). Let
K ≥ 2, n ≥ 1, D = K n , and let B = {IK , E1 , . . . , EK 2 −1 } be any Hermitian trace-orthonormal
basis of MK (C).
(a) (Exact Pure-State Duality.) For every r ≥ 0, the following three conditions are equivalent:
α |Âα | r

(i)

P

(ii)

P

|α| ≤ ∥A∥

α |Âψ,α | r

(iii) sup∥ψ∥2 =1

op for all self-adjoint A ∈ MK (C)

|α| ≤ 1 for all Householder reflections A

⊗n ;

ψ = ID − 2|ψ⟩⟨ψ| (∥ψ∥2 = 1);

|α|
α̸=0 r |⟨ψ|Eα |ψ⟩| ≤ 1.

P

(b) (Universal Purity–Weight-Enumerator Law.) For every pure state |ψ⟩ ∈ (CK )⊗n with density
matrix ρ = |ψ⟩⟨ψ| and reduced states ρS := Tr[n]\S (ρ) (S ⊆ [n]), define the weight enumerator
polynomial
X
Aψ (1, y) :=
y |α| |⟨ψ|Eα |ψ⟩|2 .
α∈{0,...,K 2 −1}n

5


Then for every y ∈ R,
Aψ (1, y) =

X

y |S| (1 − y)n−|S| K |S| Tr(ρ2S ).

(4)

S⊆[n]

In particular, for every y ∈ [0, 1],
n

Aψ (1, y) ≤ 1 + (K − 1)y ,

(5)

and for any fixed y ∈ (0, 1), equality holds in (5) if and only if |ψ⟩ is a product state

Nn

j=1 |ϕj ⟩.

(c) (Subcritical Product-State Ceiling.) For every r ∈ 0, (K + 1)−1/2 and every pure state
|ψ⟩ ∈ (CK )⊗n ,


r|α| |⟨ψ|Eα |ψ⟩| ≤

X


n
√
1 + (K − 1) K + 1 r .

(6)

α∈{0,...,K 2 −1}n

Proof. Part (a). Clearly (i) ⇒ (ii) because Aψ = ID − 2|ψ⟩⟨ψ| is self-adjoint with eigenvalues
{−1, +1, . . . , +1}, hence ∥Aψ ∥op = 1 (since D = K n ≥ 2). Moreover, Âψ,0 = D−1 Tr(ID −
2
2
2|ψ⟩⟨ψ|) = 1 − D
≥ 0 and Âψ,α = − D
⟨ψ|Eα |ψ⟩ for α ̸= 0, whence




2 X |α|
2 X |α|
2
+
r |⟨ψ|Eα |ψ⟩| = 1 + 
r |⟨ψ|Eα |ψ⟩| − 1 .
|Âψ,α | r|α| = 1 −
D
D
D
α
α̸=0
α̸=0

X

This immediately proves (ii) ⇔ (iii).
To show (iii) ⇒ (i), fix any nonzero self-adjoint A ∈ MK (C)⊗n ; by homogeneity we may assume
∥A∥op = 1. Since Âα ∈ R for all α, by replacing A with −A if necessary we may assume Â0 ≥ 0,
and there exist signs ϵα ∈ {−1, 1} (α ̸= 0) such that
X

|Âα | r|α| =

α


1
Tr A(ID + Hϵ ) ,
D

Hϵ :=

X

ϵα r|α| Eα .

α̸=0

Here Hϵ is self-adjoint and traceless (Tr(Hϵ ) = 0). By the variational characterization of the
operator norm of a Hermitian matrix,
∥Hϵ ∥op =

sup |⟨ψ|Hϵ |ψ⟩| ≤

∥ψ∥2 =1

sup

X

∥ψ∥2 =1 α̸=0

r|α| |⟨ψ|Eα |ψ⟩| ≤ 1

under assumption (iii). Therefore Xϵ := ID + Hϵ ⪰ 0 is positive semidefinite! Consequently, its
Schatten 1-norm equals its trace:
∥Xϵ ∥S1 = Tr(ID + Hϵ ) = D + 0 = D.
1
1
By Schatten S1 –S∞ duality, D
Tr(AXϵ ) ≤ D
∥A∥op ∥Xϵ ∥S1 ≤ 1, establishing (i).

Part (b). For each T ⊆ [n], define the support weight WT (ψ) := supp(α)=T |⟨ψ|Eα |ψ⟩|2 . ExP
panding ρ = |ψ⟩⟨ψ| = K −n α ⟨ψ|Eα |ψ⟩Eα and taking the partial trace over [n] \ S using
Tr(Ea ) = Kδa,0 , only terms with supp(α) ⊆ S survive, each multiplied by K n−|S| :
P

ρS = Tr[n]\S (ρ) =

X
1
⟨ψ|Eα |ψ⟩ Eα|S ,
K |S| supp(α)⊆S

where {K −|S|/2 Eα|S } is Hilbert–Schmidt orthonormal on MK (C)⊗|S| . By Parseval’s identity on
MK (C)⊗|S| ,
X
T ⊆S

WT (ψ) =

X

|⟨ψ|Eα |ψ⟩|2 = K |S| Tr(ρ2S )

supp(α)⊆S

6

(∀ S ⊆ [n]).

(7)


Now substitute (7) into the right-hand side of (4) and reverse the order of summation:
X

y |S| (1 − y)n−|S| K |S| Tr(ρ2S ) =

S⊆[n]

X

y |S| (1 − y)n−|S|

X

WT (ψ) y |T |

T ⊆[n]

=

X

WT (ψ)

T ⊆S

S⊆[n]

=

X

y |U | (1 − y)n−|T |−|U |

X
U ⊆[n]\T

WT (ψ) y |T | = Aψ (1, y),

T ⊆[n]

since U ⊆[n]\T y |U | (1 − y)n−|T |−|U | = (y + (1 − y))n−|T | = 1 identically for all y ∈ R. This
proves (4).
When y ∈ [0, 1], every coefficient y |S| (1 − y)n−|S| K |S| ≥ 0, and every reduced density matrix
satisfies ρS ⪰ 0 and Tr(ρS ) = 1, hence Tr(ρ2S ) ≤ (Tr ρS )2 = 1. Therefore
P

Aψ (1, y) ≤

X

(Ky)|S| (1 − y)n−|S| = (1 − y) + Ky

n

n

= 1 + (K − 1)y ,

S⊆[n]

proving (5). For y ∈ (0, 1), every weight y |S| (1 − y)n−|S| K |S| is strictly positive, so equality
holds if and only if Tr(ρ2S ) = 1 for all S ⊆ [n]. In particular, Tr(ρ2{j} ) = 1 for every singleton
S = {j}, meaning each single-qudit reduced state is pure (ρ{j} = |ϕj ⟩⟨ϕj |). By the Schmidt
decomposition across each cut {j} : [n] \ {j}, a pure state whose single-site marginals are all pure
N
is necessarily a product state |ψ⟩ = nj=1 |ϕj ⟩ (up to global phase). Conversely, every product
state has Tr(ρ2S ) = 1 for all S, attaining equality in (5).
√
Part (c). The case r = 0 is trivial (1 ≤ 1). For r ∈ (0, (K + 1)−1/2 ], set c := K + 1 and
y := cr ∈ (0, 1]. Applying Cauchy–Schwarz across all α ∈ {0, . . . , K 2 − 1}n and invoking (5) yields
X

r|α| |⟨ψ|Eα |ψ⟩| =

α

X  r |α|/2 

· (cr)|α| |⟨ψ|Eα |ψ⟩|2

c

α

!
X  r |α| 1/2

≤

α

c

1/2

1/2

Aψ (1, cr)

n/2
r n/2
≤ 1 + (K − 1)
1 + (K − 1)cr
c

n
√
= 1 + (K − 1) K + 1 r ,


2


√
K 2 −1
since √
= (K − 1) K + 1.
K+1
Remark 3.2 (Relation to Shor–Laflamme/Rains Weight Enumerators and Explicit Entanglement
Deficits). For K = 2 in the Pauli basis, Aψ (1, y) is the quantum weight enumerator of Shor and
Laflamme [14], and (4) is the pure-state specialization of Rains’ purity expansion of quantum weight
enumerators [12]; our three-line binomial derivation extends it directly to arbitrary qudit dimension
K ≥ 2 and arbitrary Hermitian trace-orthonormal
basis B, where coupling it with Schatten duality
√
and equalized Cauchy–Schwarz at c = K + 1 yields the exact quantum Boolean radius in Section 4.
P
The entanglement deficit (1 + (K − 1)y)n − Aψ (1, y) = S y |S| (1 − y)n−|S| K |S| (1 − Tr(ρ2S )) directly
quantifies multipartite entanglement across all bipartitions:
• For any 2-qubit pure state with Schmidt form |ψ(θ)⟩ = cos θ|00⟩ + sin θ|11⟩ and tangle
t = sin2 (2θ) ∈ [0, 1], Tr(ρ2{1} ) = Tr(ρ2{2} ) = 1 − 2t , giving the exact identity
Aψ(θ) (1, y) = (1 + y)2 − 2t y(1 − y).
• For the 3-qubit GHZ state |GHZ3 ⟩ = √12 (|000⟩ + |111⟩) (Tr(ρ2S ) = 12 for |S| ∈ {1, 2}),
AGHZ3 (1, y) = 1 + 3y 2 + 4y 3 = (1 + y)3 − 3y(1 − y 2 ).
7


• For the 3-qubit W state |W3 ⟩ = √13 (|001⟩ + |010⟩ + |100⟩) (Tr(ρ2S ) = 59 for |S| ∈ {1, 2}),
3
3
2
8
AW3 (1, y) = 1 + 13 y + 3y 2 + 11
3 y = (1 + y) − 3 y(1 − y ).

All three identities are verified symbolically with zero floating-point arithmetic in our companion
suite. Notice also that for y > 1, the factor (1 − y)n−|S| alternates in sign, allowing entangled states
to exceed (1 + (K − 1)y)n —precisely the mechanism driving the phase transition in Section 5.

4

Exact Quantum Boolean Radius for Qubits and General Qudits

Theorem 3.1 immediately settles the exact value of qBrn,2,Pauli (all) for all n ≥ 1 and the sharp
basis-infimum for all K ≥ 2.
Theorem 4.1 (Exact Quantum Boolean Radius). Let K ≥ 2 and n ≥ 1.
(a) (Universal Qudit Lower Bound and Single-Site Upper Bound.) For every Hermitian traceorthonormal basis B = {IK , E1 , . . . , EK 2 −1 } of MK (C), define the single-qudit Bloch ℓ1 √
P 2 −1
maximum L1 (B) := max∥ϕ∥2 =1 K
a=1 |⟨ϕ|Ea |ϕ⟩|. Then L1 (B) ≤ (K − 1) K + 1 and
21/n − 1
21/n − 1
√
≤ qBrn,K,B (all) ≤
.
L1 (B)
(K − 1) K + 1

(8)

(b) (Exact Qubit√Pauli Formula—Resolution of [18, Remark 5.6].) For K = 2 in the Pauli basis,
L1 (Pauli) = 3, and hence for every n ≥ 1:
qBrn,2,Pauli (all) =

21/n − 1
√
,
3

ln 2
lim n qBrn,2,Pauli (all) = √ ≈ 0.400189.
3

n→∞

(9)

(c) (Exact Basis Infimum for All K ≥ 2.) For every K ≥ 2, there exists an explicit Hermitian
trace-orthonormal basis B∗ of MK (C), obtained from GM(K) by
√ a single real orthogonal
Householder reflection in O(K 2 − 1), satisfying L1 (B∗ ) = (K − 1) K + 1. Consequently, for
every K ≥ 2 and every n ≥ 1,
inf qBrn,K,B (all) = qBrn,K,B∗ (all) =
B

21/n − 1
√
.
(K − 1) K + 1

(10)

1/n

2 √−1
Proof. Part (a). Set rn,K := (K−1)
. Since K ≥ 2 and n ≥ 1, we have 2 ≤ K n , equivalently
K+1

21/n ≤ K, so 21/n − 1 ≤ K − 1 and hence rn,K ≤ (K + 1)−1/2 . Thus rn,K lies strictly in (or at the
endpoint of) the subcritical window of Theorem 3.1(c). For every pure state |ψ⟩ ∈ (CK )⊗n , (6)
gives
1+

X |α|

X |α|

α̸=0

α

rn,K |⟨ψ|Eα |ψ⟩| =

rn,K |⟨ψ|Eα |ψ⟩| ≤


n
√
1 + (K − 1) K + 1 rn,K
= (21/n )n = 2.

|α|

Therefore α̸=0 rn,K |⟨ψ|Eα |ψ⟩| ≤ 1 for all unit vectors |ψ⟩. By Theorem 3.1(a), qBrn,K,B (all) ≥
rn,K .
P 2 −1
For the upper bound, let |ϕ∗ ⟩ ∈ CK achieve L1 (B) = K
(by Cauchy–Schwarz
a=1 |⟨ϕ∗ |Ea |ϕ∗ ⟩|p
PK 2 −1
2
2
on a=1√ |⟨ϕ∗ |Ea |ϕ∗ ⟩| = K Tr((|ϕ∗ ⟩⟨ϕ∗ |) ) − 1 = K − 1, we have L1 (B) ≤ (K 2 − 1)(K − 1) =
(K − 1) K + 1). Taking the product state |ψ∗ ⟩ = |ϕ∗ ⟩⊗n gives
P

X

r|α| |⟨ψ∗ |Eα |ψ∗ ⟩| = 1 + L1 (B) r

α̸=0

8

n

− 1.


1/n

−1
For every r > 2L1 (B)
, this sum strictly exceeds 2 − 1 = 1, so by Theorem 3.1(a) the Householder
1/n

−1
reflection Aψ∗ = I − 2|ψ∗ ⟩⟨ψ∗ | violates the Bohr inequality. Hence qBrn,K,B (all) ≤ 2L1 (B)
.
√ +Z satisPart (b). For K = 2 and B = Pauli, the Clifford magic state ρmagic = 12 I + X+Y
3


fies ρ†magic = ρmagic , Tr(ρmagic ) = 1, and ρ2magic = ρmagic (hence is a pure state |ϕ∗ ⟩⟨ϕ∗ |) with
√
√
|⟨ϕ∗ |σa |ϕ∗ ⟩| = √13 for a ∈ {1, 2, 3}. Thus L1 (Pauli) = 3 = (2 − 1) 2 + 1, so both sides of (8)
coincide and yield (9).
2

Part (c). Fix K ≥ 2 and let {G1 , . . . , GK 2 −1 } be the traceless elements of GM(K). Let v ∈ RK −1
be the Bloch vector of the pure state |0⟩⟨0|, i.e., va := ⟨0|Ga |0⟩. By (7) for n = 1, ∥v∥22 =
K Tr((|0⟩⟨0|)2 ) − 1 = K − 1. Consider the flat target vector
1
2
w := √
(1, 1, . . . , 1)T ∈ RK −1 ,
K +1
2

−1
which satisfies ∥w∥22 = KK+1
= K − 1 = ∥v∥22 . Define Q ∈ O(K 2 − 1) to be IK 2 −1 if v = w, and
otherwise the real orthogonal Householder reflection
2
Q := IK 2 −1 −
(v − w)(v − w)T ∈ O(K 2 − 1).
∥v − w∥22
2

−1
Since ∥v∥22 = ∥w∥22 , we have 2(v−w)T v = ∥v−w∥22 , hence Qv = w. Setting Ea∗ := K
b=1 Qab Gb for
1
2
∗
1 ≤ a ≤ K − 1 and E0 := IK yields a Hermitian trace-orthonormal basis B∗ (since K Tr(Ea∗ Eb∗ ) =
1
(QQT )ab = δab ) in which ⟨0|Ea∗ |0⟩ = (Qv)a = √K+1
for all a = 1, . . . , K 2 − 1. Thus L1 (B∗ ) =
√
PK 2 −1 1
√
= (K − 1) K + 1, so (8) forces equality in (10).
a=1
K+1

P

√
Table 1: Exact n-qubit quantum Boolean radius qBrn,2,Pauli (all) = (21/n − 1)/ 3 (Theorem 4.1(b))
compared with the prior lower bound (21/n − 1)/9 of Volberg–Zhang [18, Remark 5.6] and the
classical Boolean radius Brn (all) = 21/n − 1 of Defant–Mastyło–Pérez [6].
VZ24 2

1/n

−1

Exact qBrn,2,Pauli (all)

DMP18 21/n − 1

n qBrn,2,Pauli (all)

1
2
3
4
5
10
100

0.111111
0.046024
0.028880
0.021023
0.016522
0.007975
0.000773

0.577350
0.239146
0.150065
0.109239
0.085851
0.041438
0.004016

1.000000
0.414214
0.259921
0.189207
0.148698
0.071773
0.006956

∞ (×n)

0.077016

0.400189

0.693147

0.577350
0.478293
0.450196
0.436955
0.429255
0.414384
0.401579
√
ln 2/ 3

n

9

Table 1 summarizes the exact improvement over [18, Remark 5.6] across n. For K ≥ 3 in
the fixed generalized Gell–Mann basis GM(K), the universal lower bound rn,K and the productstate upper bound (21/n − 1)/L1 (GM(K)) differ only √
by a small basis-shape factor: for instance,
numerical
optimization
gives
L
(GM(3))
≈
3.7836
vs.
2
4 = 4 (within
5.4%), L1 (GM(4)) ≈ 6.1634
1
√
√
vs. 3 5 ≈ 6.7082 (within 8.1%), and L1 (GM(5)) ≈ 8.8644 vs. 4 6 ≈ 9.7980 (within 9.5%).

5

Entanglement Phase Transition of the Weighted Pauli/Qudit
ℓ1 -Norm

A natural
arises from Theorem 3.1(c): does the product-state ceiling Pn,K (r) := 1 +
√ question
n
(K − 1) K + 1 r govern the locality-weighted ℓ1 -norm
Mn,K,B (r) :=

sup

X

∥ψ∥2 =1 α∈{0,...,K 2 −1}n

9

r|α| |⟨ψ|Eα |ψ⟩|


for all r ≥ 0, or does entanglement eventually
break product-state optimality at larger r? Note that

−n
at r = 1 and K = 2, log2 2 Mn,2,Pauli (1) is precisely one-half the maximal stabilizer Rényi- 12
entropy (magic) of n-qubit pure states [10]. We prove that Mn,K,B (r) undergoes an entanglement
phase transition between a subcritical regime governed by the product-state ceiling Pn,K (r) and a
supercritical entangled-dominant regime, localized to the explicit window [rrig (K), rHaar (K)].
Theorem 5.1 (Entanglement Phase Transition). Let K ≥ 2 and let B = {IK , E1 , . . . , EK 2 −1 } be
any Hermitian trace-orthonormal basis of MK (C). Define the thresholds
√
√
1
K +1+ K
√ √
rrig (K) := √
.
,
rHaar (K) :=
K +1
(1 + K) K + 1
(a) (Subcritical Product Ceiling and Exact Parseval Tangency.) For every r ∈ [0, rrig (K)] and
every n ≥ 1,
n

√
Mn,K,B (r) ≤ 1 + (K − 1) K + 1 r ,
attained with exact equality by product states for all n ≥ 1 in every L1 -maximal basis
(in particular in Pauli for K = 2 and in the Householder basis B∗ for every K ≥ 2).
Moreover, throughout the subcritical regime r ∈ [0, rrig (K)) where both upper bounds apply,
the purity ceiling is strictly tighter than the global Parseval–Cauchy–Schwarz upper bound
n/2
K(1 + (K 2 − 1)r2 )
and is exactly tangent to it at r = rrig (K) via the universal identity
2
√
2
√
 
K 1 + (K 2 − 1)r2 − 1 + (K − 1) K + 1 r
= (K − 1) K + 1 r − 1
≥ 0.

(11)

(b) (Non-Asymptotic Haar-State Lower Bound via Exact S4 Weingarten Moments.) For every
n ≥ 1, D = K n , and every traceless basis operator Eα (α =
̸ 0), a Haar-random pure state
|ψ⟩ ∼ Haar(CD ) satisfies
3D2 + 6 Tr(Eα4 )
9
<
,
D(D + 1)(D + 2)(D + 3)
(D + 1)2
(12)


1
and hence E |⟨ψ|Eα |ψ⟩| ≥ 3√D+1
. Consequently, for every n ≥ 1 and every r ≥ 0,
E ⟨ψ|Eα |ψ⟩2 =


1
,
D+1

E ⟨ψ|Eα |ψ⟩4 =


"

Mn,K,B (r) ≥ Eψ∼Haar

#
X

r

|α|

|⟨ψ|Eα |ψ⟩|

α

n

1 + (K 2 − 1)r − 1
1
√
≥ 1+
≥ √
3 Kn + 1
3 2

1 + (K 2 − 1)r
√
K

(13)

!n

.

For K = 2 and B = Pauli, one has the exact closed-form Beta moment
1−2n

Eψ∼Haar |⟨ψ|σα |ψ⟩| = 2


2n − 1
2n−1

!

=

r


2 −n/2
2
1 + O(2−n )
π

(α ̸= 0).

(14)

(c) (Supercritical Exponential Entanglement Advantage.) For every K ≥ 2 and every r >
rHaar (K),
1 + (K 2 − 1)r
√
ρK (r) := √
 > 1,
K 1 + (K − 1) K + 1 r
1
and therefore Mn,K,B (r)/Pn,K (r) ≥ 3√
ρ (r)n → +∞ exponentially as n → ∞. The
2 K
threshold ratio satisfies
"√
!
√
√
√
rHaar (K)
K +1+ K
3+ 2
√
√ , 2 ≈ [1.303225, 2).
=
∈
rrig (K)
1+ 2
1+ K

10


In particular, rHaar (K) < 1 for every K ≥ 2 via the exact identity
√
2
2
K 3/2 − 1 − (K − 1)2 (K + 1) = K K − 1 > 0,

(15)

so Haar-random entangled states beat every product state exponentially at r = 1 in every
local dimension K ≥ 2. Furthermore, matching (13) at r = 1 against the global Parseval–
n/2
Cauchy–Schwarz upper bound Mn,K,B (1) ≤ K(1 + (K 2 − 1))
= K 3n/2 determines the
exact unweighted asymptotic growth rate for every K ≥ 2 and every basis B:
lim Mn,K,B (1)1/n = K 3/2 .

(16)

n→∞

√
For K = 2 in the Pauli basis, (16) gives limn→∞ Mn,2,Pauli (1)1/n = 2 2, pinning the
√ maximal
1
1
asymptotic stabilizer Rényi- 2 entropy density limn→∞ n maxψ M1/2 (ψ) = 2 log2 (2 2) − 2 =
1 [10].
(d) (Exact 2-Qubit Rotated-Bell Crossover.) For n = 2, K = 2, and B = Pauli, let UQ :=
√i (X + Y + Z) ∈ SU (2) and let |ψQ ⟩ := (I2 ⊗ UQ ) |01⟩−|10⟩
√
. Then
3
2
r|s| |⟨ψQ |σs |ψQ ⟩| = 1 + 5r2 ,

X
s∈{0,1,2,3}2

which√strictly exceeds √
the product ceiling (1 +
(1 + 3 r)2 = 2r(r − 3)).

√

3 r)2 if and only if r >

√

3 (since (1 + 5r2 ) −

Proof. Part (a). The subcritical bound and its exactness on Pauli and B∗ follow directly from
Theorem 3.1(c) and Theorem 4.1. Expanding the left-hand side of (11) directly yields
2
√
 
K 1 + (K 2 − 1)r2 − 1 + (K − 1) K + 1 r
√
= (K − 1) − 2(K − 1) K + 1 r + (K − 1)(K + 1)r2
√
2
= (K − 1) K + 1 r − 1 ,
which vanishes if and only if r = (K + 1)−1/2 = rrig (K).
Part (b). By unitary invariance of the Haar measure on the unit sphere of CD (Schur–Weyl
duality), the t-th moment operator of |ψ⟩⟨ψ| is the normalized projector onto Symt (CD ):
Eψ∼Haar (|ψ⟩⟨ψ|)⊗t =


X
1
Pπ ,
D(D + 1) · · · (D + t − 1) π∈S
t

where Pπ permutes the t tensor factors of (CD )⊗t . Consequently, for any operator E ∈ MD (C),
E ⟨ψ|E|ψ⟩t =


X Y
1
Tr(E |c| ).
D(D + 1) · · · (D + t − 1) π∈S c∈cyc(π)
t

Fix α ̸= 0 and set E := Eα , which is Hermitian with Tr(E) = 0 and Tr(E 2 ) = D. For t = 2, S2 has
one identity permutation contributing (Tr E)2 = 0 and one transposition contributing Tr(E 2 ) = D,
D
1
yielding E[⟨ψ|Eα |ψ⟩2 ] = D(D+1)
= D+1
. For t = 4, every permutation π ∈ S4 with a fixed point
(1-cycle) contributes a factor Tr(E) = 0 and vanishes. The 9 derangements of S4 partition into
exactly 3 double transpositions of cycle type (2, 2), each contributing (Tr(E 2 ))2 = D2 , and 6
four-cycles of cycle type (4), each contributing Tr(E 4 ). This establishes the equality in (12).
To bound Tr(Eα4 ) uniformly over all bases B, let λ1 , . . . , λK ∈ R be the eigenvalues of a
P
PK
2
2
4
4
single-site basis element Ea (a ≥ 1). Since K
j=1 λj = Tr(Ea ) = K, we have Tr(Ea ) =
j=1 λj ≤
PK
4 ) = K). Taking products across the n tensor sites gives
( j=1 λ2j )2 = K 2 (while for a = 0, Tr(IK
Tr(Eα4 )

=

n
Y

Tr(Eα4 j ) ≤ K 2|α| K n−|α| = K n+|α| ≤ K 2n = D2 .

j=1

11


Hence 3D2 + 6 Tr(Eα4 ) ≤ 9D2 . Since (D + 2)(D + 3) = D2 + 5D + 6 > D2 + D = D(D + 1) for all
D ≥ 1, we obtain
E ⟨ψ|Eα |ψ⟩4 ≤


9D2
9
<
.
D(D + 1)(D + 2)(D + 3)
(D + 1)2

Now apply Hölder’s inequality to X := |⟨ψ|Eα |ψ⟩| with conjugate exponents 3/2 and 3:
E[X 2 ] = E X 2/3 · X 4/3 ≤ (E[X])2/3 (E[X 4 ])1/3 ,


so
E[X] ≥


(D + 1)−3/2
(E[X 2 ])3/2
1
>
= √
.
3(D + 1)−1
(E[X 4 ])1/2
3 D+1

1
Summing over all α (with the α = 0 term equal to 1, and using 1 ≥ 3√D+1
and D + 1 ≤ 2D for
D ≥ 1) yields (13).
For K = 2 and B = Pauli, every non-identity Pauli string σα (α ̸= 0) has eigenvalues +1 and
P
2
−1, each of multiplicity m := 2n−1 . Writing |ψ⟩ in an eigenbasis of σα , the sum B := m
j=1 |ψj | of
the squared amplitudes on the +1 eigenspace follows the symmetric Beta distribution Beta(m, m)
on [0, 1], and ⟨ψ|σα |ψ⟩ = 2B − 1. A direct Beta integral gives

E |2B − 1| =


2
B(m, m)

Z 1
1/2

(2x − 1) xm−1 (1 − x)m−1 dx

2m − 1
1
2
,
·
· 2−2m = 21−2m
=
m
B(m, m) m
!

2

d
−xm (1 − x)m /m = (2x − 1)xm−1 (1 − x)m−1 and B(m, m) = ((m−1)!)
since dx
(2m−1)! , establishing (14).


Part (c). The condition ρK (r) > 1 rearranges to


q


(K 2 − 1) − (K − 1) K(K + 1) r >

√

K − 1.

√
√
√
Factoring the left-hand coefficient
√ as (K √− 1) K + 1(√ K + 1 −√ K)√ > 0 and√multiplying
numerator√and denominator
by ( K + 1 + K) (using ( K + 1 − K)( K + 1 + K) = 1 and
√
K − 1 = ( K − 1)( K + 1)) yields the exact threshold
√
√
√
K −1
K +1+ K
√
√ √
√
√
r >
=
= rHaar (K).
(K − 1) K + 1( K + 1 − K)
(1 + K) K + 1
√
√
√
√
(K)
K+1+
√ K . Setting u :=
Dividing by rrig (K) = (K + 1)−1/2 gives rrHaar
=
K ≥ 2, we rewrite
rig (K)
1+ K
√
√
u2
u2 + 1 + u
u2 + 1 − 1
√
= 1+
= 1+
,
u+1
u+1
(u + 1)( u2 + 1 + 1)
u
u
whose derivative with respect to u > 0 is strictly positive (since u 7→ u+1
and u 7→ √u2 +1+1
are both strictly increasing and positive on (0, ∞)), with limit 2 as u → ∞. At r = 1,
K 3/2
√
ρK (1) = 1+(K−1)
> 1 follows directly from the polynomial identity (15), which is strictly
K+1
positive for every K ≥ 2. Moreover, Cauchy–Schwarz
combined with the pure-state Parseval
√
P
identity α |⟨ψ|Eα |ψ⟩|2 = K n gives Mn,K,B (1) ≤ K 2n · K n = K 3n/2 , while (13) at r = 1 yields
1
Mn,K,B (1) ≥ 3√
K 3n/2 ; taking n-th roots and letting n → ∞ establishes (16).
2
†
Part (d). One checks directly that UQ
UQ = 13 (X + Y + Z)2 = I2 and det(UQ ) = 1, and its adjoint
√
action on Pauli matrices is the π-rotation around (1, 1, 1)/ 3:

†
UQ
σb UQ =

3
X
a=1

−1 2
2
1

Q =  2 −1 2  ∈ SO(3).
3
2
2 −1


Qab σa ,

12




√
For the singlet |Ψ− ⟩ = |01⟩−|10⟩
, we have ⟨Ψ− |(σa ⊗ I)|Ψ− ⟩ = ⟨Ψ− |(I ⊗ σb )|Ψ− ⟩ = 0 and
2
⟨Ψ− |(σa ⊗ σb )|Ψ− ⟩ = −δab for a, b ∈ {1, 2, 3}. Hence |ψQ ⟩ = (I2 ⊗ UQ )|Ψ− ⟩ has vanishing weight-1
Pauli expectations and weight-2 expectations ⟨ψQ |(σa ⊗ σb )|ψQ ⟩ = −Qab . Therefore

r|s| |⟨ψQ |σs |ψQ ⟩| = 1 + r2

X
s∈{0,1,2,3}2

and (1 + 5r2 ) − (1 +

3
X


|Qab | = 1 + r2 3 ·

a,b=1

√

2
1
+6·
3
3


= 1 + 5r2 ,

√
√
√
3 r)2 = 2r2 − 2 3 r = 2r(r − 3) > 0 ⇐⇒ r > 3.

−1/2 vs. r
Table 2: Entanglement phase-transition thresholds rrig (K)
Haar (K) (Theo√ = (K + 1)
rem 5.1), unweighted (r = 1) product base 1 + (K − 1) K + 1 vs. Haar base K 3/2 , and exact
√
−1
n = 1 worst-basis quantum Boolean radius inf B qBr1,K,B (all) = (K − 1) K + 1 .

K

rrig (K)

rHaar (K)

rHaar /rrig

P1,K (1)

K 3/2

inf B qBr1,K,B (all)

2
3
4
5
10
20

0.577350
0.500000
0.447214
0.408248
0.301511
0.218218

0.752418
0.683013
0.631476
0.591110
0.469325
0.361084

1.303225
1.366025
1.412023
1.447917
1.556576
1.654694

2.732051
5.000000
7.708204
10.797959
30.849623
88.068938

2.828427
5.196152
8.000000
11.180340
31.622777
89.442719

0.577350
0.250000
0.149071
0.102062
0.033501
0.011485

Table 2 exhibits the sharp quantitative window [rrig (K), rHaar (K)] across local dimensions
K. Note that our numerical experiments on n = 2 qubits
over all 215 = 32,768 sign
√ (exhaustive
15
2
vectors ϵ ∈ {±1} ) confirm that M2,2,Pauli (r) = (1 + 3 r) holds even up to r = 1, so for n = 2
the exact onset √
of entanglement advantage occurs strictly above r = 1 (and by Theorem 5.1(d)
at most at r = 3), whereas as n → ∞ the thermodynamic critical point rc (K, B) := inf{r >
0 : lim supn→∞ Mn,K,B (r)1/n > 1 + L1 (B) r} is rigorously pinned to [rrig (K), rHaar (K)] for every
L1 -maximal basis B (and satisfies rc (K, B) ≤ rHaar (K) for every basis B).

6

Non-Hermitian Collapse, ℓ2 -Bohr Radius, and Centered Operators

In [18, Remark 5.4], Volberg and Zhang remarked that their reduction to real-valued Boolean
functions requires self-adjointness A = A† and left the case of general (non-Hermitian) operators
A ∈ M2 (C)⊗n open. We show that the answer is a sharp dichotomy: the standard ℓ1 -Bohr radius
collapses identically to zero, while two canonical complex variants remain strictly positive.
Theorem 6.1 (Non-Hermitian Collapse vs. ℓ2 -Bohr and Centered Complex Radii). Let K ≥ 2,
n ≥ 1, and let B = {IK , E1 , . . . , EK 2 −1 } be any Hermitian trace-orthonormal basis of MK (C).
(a) (Exact Non-Hermitian Collapse.) For all n ≥ 1, K ≥ 2, and every B,
qBrC
n,K,B (all) = 0.
(The identical construction fε (x) = 1 + iεx1 shows that the classical complex Boolean radius
n
BrC
n (all) for functions f : {−1, 1} → C also vanishes identically.)
(b) (Non-Hermitian ℓ2 -Bohr Radius.) Define
(2)

n

qBrn,K,B (all) := sup r ≥ 0 : |Â0 |2 +

X
α̸=0

13

|Âα | r|α|

2

≤ ∥A∥2op

o

∀ A ∈ MK (C)⊗n .


Then for all n ≥ 1, K ≥ 2, and every B,
s
(2)

qBrn,K,B (all) ≥

21/n − 1
,
K2 − 1

(17)

(2)

with exact equality qBr1,2,Pauli (all) = √13 at n = 1, K = 2.
(c) (Centered Complex Operators.) For the class of all (possibly non-Hermitian) traceless
operators (Â0 = 0),
s

21/n − 1
≤ qBrC,0
n,K,B (all) ≤ qBrn,K,B (hom),
K2 − 1

(18)

√1
with exact equality qBrC,0
1,2,Pauli (all) = 3 at n = 1, K = 2.
⊗(n−1)

Proof. Part (a). Fix any r > 0. Consider Aε := ID + iε(E1 ⊗ IK
Hermitian,
⊗(n−1)
A†ε Aε = ID + ε2 (E12 ⊗ IK
),
and hence ∥Aε ∥op =

) for ε > 0. Since E1 is

q

1 + ε2 ∥E1 ∥2op . Because Tr(E12 ) = K, we have 1 ≤ ∥E1 ∥2op ≤ K. On

the other hand, Aε has only two nonzero Fourier coefficients, Âε,0 = 1 and Âε,(1,0,...,0) = iε, so

P
|α| = 1 + εr. Choosing ε := min 1, r > 0, we have ε∥E ∥2 ≤ εK ≤ r, whence
1 op
α |Âε,α |r
K
(1 + εr)2 − 1 + ε2 ∥E1 ∥2op
Thus

α |Âε,α |r

P


= ε 2r + εr2 − ε∥E1 ∥2op


≥ ε r + εr2


> 0.

|α| > ∥A ∥ . Since r > 0 was arbitrary, qBrC
ε op
n,K,B (all) = 0.

Part (b). For any A ∈ MK (C)⊗n , Parseval’s identity gives |Â0 |2 + α̸=0 |Âα |2 = D−1 Tr(A† A) ≤
P
∥A∥2op , so α̸=0 |Âα |2 ≤ ∥A∥2op − |Â0 |2 . Applying Cauchy–Schwarz over α ̸= 0,
P

2


X




|Âα | r|α|  ≤ 

α̸=0


X

α̸=0

r2|α|  


X


|Âα |2  =

1 + (K 2 − 1)r2

n

α̸=0

−1

X

|Âα |2 .

α̸=0

q

P
n
21/n −1
, the prefactor 1 + (K 2 − 1)r2 − 1 ≤ 1, so |Â0 |2 + ( α̸=0 |Âα |r|α| )2 ≤
K 2 −1
|Â0 |2 + (∥A∥2op − |Â0 |2 ) = ∥A∥2op , proving (17).
√
√ +Z . Since
At n = 1, K = 2 in the Pauli basis, fix a ∈ [0, 1) and set A := aI2 + i 1 − a2 X+Y
3
(X + Y + Z)2 √
=√
3I2 , we have A† A = (a2 + (1 − a2 ))I2 = I2 , so ∥A∥op = 1, while |Â0 |2 = a2 and
P
3 1 − a2 r. Thus a2 + 3(1 − a2 )r2 ≤ 1 holds if and only if r ≤ √13 , proving exact
s̸=0 |Âs |r =
(2)
equality qBr1,2,Pauli (all) = √13 .

Whenever r ≤


Part (c). If Â0 = 0, the ℓ2 -Bohr inequality in Part (b) reduces directly to α̸=0 |Âα |r|α| ≤ ∥A∥op ,
immediately yielding the lower bound in (18). The upper bound holds because every homogeneous
self-adjoint operator of degree d ≥ 1 is traceless (Â0 = 0).√At n = 1, K = 2, the Hermitian operator
P
C,0
√ +Z has Â0 = 0, ∥A∥op = 1, and
A = X+Y
3 r, forcing qBr1,2,Pauli
(all) = √13 .
s̸=0 |Âs |r =
3
P

7

Strict Quantum–Classical Separation for Homogeneous Observables

We now turn to the homogeneous and fixed-degree classes
hom, (= d), and (≤ d), resolving
q
n
whether the asymptotic quantum homogeneous radius ln n qBrn,K,B (hom) is strictly separated
from the classical Boolean limit 1 of [6, Theorem 1.2].
We first record a simple, basis-invariant algebraic lemma.
14


Lemma 7.1 (Basis-Invariant Second-Moment Casimir). For every K ≥ 2 and every Hermitian
trace-orthonormal basis B = {IK , E1 , . . . , EK 2 −1 } of MK (C),
2 −1
KX

Ea2 = (K 2 − 1)IK ,

(19)

a=1

and consequently, for every n ≥ 1 and 1 ≤ d ≤ n,
!

X

n
(K 2 − 1)d IK n .
d

=

Eα2

|α|=d

(20)

Proof. Let B ′ be any other Hermitian trace-orthonormal basis of MK (C), related to B by an
P 2 −1
orthogonal matrix Q ∈ O(K 2 − 1) via Ea′ = K
b=1 Qab Eb . Then
2 −1
KX

(Ea′ )2

=

a=1
2

2 −1 K 2 −1
KX
 X

2 −1
KX


Qab Qac Eb Ec =

a=1

b,c=1

Eb2 .

b=1

2

−1 2
K −1 2
Thus K
a=0 Ea = IK +
a=1 Ea is invariant under all Hermitian trace-orthonormal bases.
Evaluating
it
in
the
Hermitian
matrix-unit basis (or directly in the complex orthonormal basis
√
P
{ K|j⟩⟨k|}0≤j,k<K , since a Ea Ea† is invariant under all unitary changes of trace-orthonormal
basis) gives

P

P

2 −1
KX

Ea2 =

a=0

K−1
X

√

 √

K|j⟩⟨k|

K|k⟩⟨j| = K


j,k=0



Eα2

|α|=d

=

X

2

−1
O KX


|S|=d

|j⟩⟨j| = K 2 IK .

j,k=0

Subtracting E02 = IK yields (19). Summing over all
X

K−1
X

n
d subsets S ⊆ [n] of size d gives



Ea2  ⊗ I[n]\S

!

n
(K 2 − 1)d IK n ,
d

=

j∈S a=1

proving (20).
Let BH=d
MK ,B denote the least constant C such that ∥ÂB ∥ 2d ≤ C∥A∥op for all n ≥ 1 and all
d+1

degree-d homogeneous self-adjoint A ∈ MK (C)⊗n , and define the exponential growth base
B(K, B) := lim sup BH=d
MK ,B

1/d

.

d→∞

Theorem 7.2 (Strict Quantum–Classical Separation on hom and Fixed-Degree Bounds). Let
K ≥ 2 and let B = {IK , E1 , . . . , EK 2 −1 } be any Hermitian trace-orthonormal basis of MK (C).
(a) (Fixed-Degree Two-Sided Bounds.) For every n ≥ 1 and every 1 ≤ d ≤ n,
1
BH=d
MK ,B

1/d

d−1

(K 2 − 1) 2d

d−1

n 2d2
d

≤ qBrn,K,B (= d) ≤

1/(2d)

2n ln K + 2 ln 2 + 1
√
1/(2d)
K 2 − 1 nd
d−1

In particular, for every fixed d ≥ 1, qBrn,K,B (= d) = ΘK,d n− 2d
in the Pauli basis at degree 1,
1
qBrn,2,Pauli (= 1) = qBrn,2,Pauli (≤ 1) = √
3

15


.

(21)

as n → ∞, and for K = 2

(∀ n ≥ 1).

(22)


(b) (Universal Homogeneous Separation.) For every K ≥ 2 and every basis B,
1
√
≤ lim inf
n→∞
B(K, B) K 2 − 1

r

n
qBrn,K,B (hom)
ln n
r
n
1
≤ lim sup
qBrn,K,B (hom) ≤ √
< 1.
ln n
n→∞
K2 − 1

(23)

√
p
Here B(K, B) ≤ MB K 2 − 1 ≤ K(K 2 − 1) < ∞ unconditionally for every K ≥ 2 and √
every
basis B by a self-contained six-line reduction (where MB := max1≤a≤K 2 −1 ∥Ea ∥op ≤ K);
sharper linear-in-K bounds B(K, B) ≤ K + O(ln2 K) are also available via chromatic Gell–
Mann/basis-equivalence reductions [16, 8].
(c) (Sharpening of [18, Theorem 5.5] for Qubits.) For K = 2 √
and B = Pauli, we have MPauli = 1,
so the same self-contained reduction gives B(2, Pauli) ≤ 3, yielding
1
≤ lim inf
n→∞
3

r

n
qBrn,2,Pauli (hom) ≤ lim sup
ln n
n→∞

which strictly tightens (3) from

√ ,1
3 3

 1


to

1

√1
3

3,


r

n
1
qBrn,2,Pauli (hom) ≤ √ ,
ln n
3

(24)

from both sides (cutting the upper-to-lower
q

ratio by 3×) and proves strict quantum–classical separation against limn→∞ lnnn Brn (hom) =
1. Moreover, for every fixed d ≥ 2 and every n ≥ 2, combining [18, Theorem 5.5] and [6,
2
Pn
X +Y +Z
Theorem 4.1] with the rotated degree-2 witness Arot := I − n22
(Sj := j √j3 j )
j=1 Sj
yields the exact decay exponent
Ωd (n−1/2 ) ≤ qBrn,2,Pauli (≤ d) ≤ qBrn,2,Pauli (≤ 2) ≤ p

1
.
3(n − 1)

Proof. Part (a). For the lower bound in
(21), let A = A† ∈ MK (C)⊗n be homogeneous of degree
n
d ∈ {1, . . . , n}. There are Nn,K,d := d (K 2 − 1)d multi-indices with |α| = d. For d ≥ 2, applying
2d
2d
Hölder’s inequality with conjugate exponents p = d+1
and q = d−1
together with the definition of
=d
BHMK ,B yields
X

n
d

d−1
2d

|Âα | ≤ Nn,K,d ∥Â∥p ≤

|α|=d

! d−1
2d

d−1

(K 2 − 1) 2 BH=d
MK ,B ∥A∥op .

(For d = 1, p = 1 and d−1
2d = 0, so the same inequality holds directly.) Taking d-th roots gives the
lower bound in (21).
For the upper bound in (21), consider the random degree-d homogeneous self-adjoint operator
A =

X

εα Eα ,

|α|=d

where {εα }|α|=d are independent Rademacher signs (P(εα = ±1) = 12 ). Deterministically,
P
d
d
|α|=d |Âα | r = Nn,K,d r . By Lemma 7.1, the matrix variance parameter is exactly
!

σ 2 :=

X
|α|=d

Eα2

op

=

n
(K 2 − 1)d = Nn,K,d .
d
2

2

By the Matrix Rademacher inequality [17, Theorem 4.1] (using E[eθεα Eα ] = cosh(θEα ) ⪯ eθ Eα /2
and Lieb’s concavity theorem on MD (C), D = K n ), for every t > 0,
t2
P ∥A∥op ≥ t ≤ 2D exp − 2
2σ


16

!

t2
= 2K exp −
2Nn,K,d
n

!

.


q

Choosing t := Nn,K,d (2n ln K + 2 ln 2 + 1) gives 2K n exp(−t2 /(2Nn,K,d )) = e−1/2 < 1, so there
exists a deterministic sign choice ε∗ with ∥A(ε∗ )∥op < t. Evaluating the Bohr inequality on A(ε∗ )
forces
q

Nn,K,d (2n ln K + 2 ln 2 + 1)

Nn,K,d rd ≤

(2n ln K + 2 ln 2 + 1)1/(2d)

=⇒ r ≤

1/(2d)

Nn,K,d

=

(2n ln K + 2 ln 2 + 1)1/(2d)
,
√
1/(2d)
K 2 − 1 nd

proving the upper bound in (21).
P
For (22), let A = c0 I+ nj=1 ⃗vj ·⃗σj ∈ M2 (C)⊗n be any self-adjoint operator of degree ≤ 1 (c0 ∈ R,
⃗vj ∈ R3 ). Because the single-qubit operators ⃗vj · ⃗σj act on distinct tensor factors with eigenvalues
P
P
±∥⃗vj ∥2 , the extreme eigenvalues of A are c0 ± nj=1 ∥⃗vj ∥2 , whence ∥A∥op = |c0 | + nj=1 ∥⃗vj ∥2 . By
√
√
Cauchy–Schwarz in R3 , ∥⃗vj ∥1 ≤ 3 ∥⃗vj ∥2 , so at r = 1/ 3,
n
n
X
1 X
|c0 | + √
∥⃗vj ∥1 ≤ |c0 | +
∥⃗vj ∥2 = ∥A∥op .
3 j=1
j=1
√ +Z ⊗ I ⊗(n−1) is homogeneous of degree 1 with ∥A∥op = 1 and
Conversely, A = X+Y
3
√
3 r, forcing qBrn,2,Pauli (≤ 1) = qBrn,2,Pauli (= 1) = √13 .

|α|=1 |Âα |r =

P

Part (b). For the upper bound √
in (23), take n ≥ 8 and set d := ⌊ln n⌋ ∈ [2, n/2]. Using the
elementary Stirling bound d! ≤ e d (d/e)d , we have
n
d
and hence

!

=

n(n − 1) · · · (n − d + 1)
(n − d)d
1
≥ √
= √
d
d!
e d (d/e)
e d
√

n1/(2d)
≥ (e
d

d)−1/(2d) e1/2

q


e(n − d)
d

d

,

n−d
d . Substituting this into the upper bound of (21) gives

qBrn,K,B (hom) ≤ qBrn,K,B (= d)
≤ √

s

1
K2 − 1

As n → ∞ with d = ⌊ln n⌋, we have
e−1/2 identically!), and

q


 √ 1/(2d)
d
e−1/2 n1/(2d) 2 ln K + 2 lnn2+1 e d
.
n−d
q

d
ln n
1/(2d) = exp ln n
1/2 (which cancels
n−d ∼
n , n
2⌊ln n⌋ → e
√ 1/(2d)

(2 ln K + o(1))e d
= exp O( lnlnlnnn ) → 1. Therefore

lim sup

r

n→∞


n
1
qBrn,K,B (hom) ≤ √
< 1.
ln n
K2 − 1

1/m .
For the lower bound in (23), fix an integer d0 ≥ 2 and put Bd0 := supm>d0 (BH=m
MK ,B )
For every 1 ≤ d ≤ d0 , the lower bound in (21) gives qBrn,K,B (= d) = ΩK,d0 (n−(d0 −1)/(2d0 ) ), so
p
n/ ln n qBrn,K,B (= d) → +∞ as n → ∞ because (d0 − 1)/(2d0 ) < 1/2. For d > d0 , we have
√

d
 d−1
d−1
(K 2 − 1) 2d ≤ K 2 − 1 and nd ≤ en
, so nd 2d2 ≤ exp(hn (d)), where
d

hn (d) :=


d−1
1 + ln n − ln d
2d

(d ∈ [1, n]).

d
Differentiating gives h′n (d) = 2+ln n−d−ln
. Since 2 + ln n − d − ln d is strictly decreasing in d ≥ 1,
2d2
positive at d = 1 (for n ≥ 1), and negative at d = ln n+2 (which satisfies ln n+2 ≤ n for all n ≥ 4),
hn attains its unique global maximum on [1, n] at d∗ ∈ [1, ln n + 2] satisfying d∗ + ln d∗ = 2 + ln n.
Substituting 1 + ln n − ln d∗ = d∗ − 1 directly into hn (d∗ ) yields the exact identity

(d∗ − 1)2
d∗
1
2 + ln n − ln d∗
1
1
n
hn (d ) =
=
−
1
+
=
− 1 + ∗ = ln ∗
∗
∗
2d
2
2d
2
2d
2
d


∗

17


+

1
.
2d∗


Since d∗ = (1 + o(1)) ln n, we obtain exp(hn (d∗ )) = (1 + o(1)) n/ ln n uniformly over all d ∈ [1, n].
Consequently, for every fixed d0 ≥ 2,
p

lim inf
n→∞

r

n
qBrn,K,B (hom) = lim inf min
n→∞ d0 <d≤n
ln n

r

n
1
√
.
qBrn,K,B (= d) ≥
ln n
Bd0 K 2 − 1

Letting d0 → ∞ gives Bd0 →
(23).
√ B(K, B), establishing
p
To prove B(K, B) ≤ MB K 2 − 1 ≤ K(K 2 − 1) completely self-containedly√
for every K ≥ 2
and every Hermitian trace-orthonormal basis B (cf. [2, 8]), set Ma := ∥Ea ∥op ∈ [1, K] for 1 ≤ a ≤
K 2 − 1 (since Tr(Ea2 ) = K) and define the density matrices ρa,± := K1 (IK ± Ma−1 Ea ) ⪰ 0. Then
Tr(ρa,± ) = 1, Tr(ρa,± E0 ) = 1, and Tr(ρa,± Eb ) = ±Ma−1 δab for 1 ≤ b ≤ K 2 − 1. Given any degree-d
P
homogeneous self-adjoint A = |α|=d Âα Eα and any axis vector c = (c1 , . . . , cn ) ∈ {1, . . . , K 2 −1}n ,

N
the Boolean function fc (x) := Tr ( nj=1 ρcj ,xj )A (x ∈ {−1, 1}n ) satisfies ∥fc ∥∞ ≤ ∥A∥op and
Q
has Fourier–Walsh coefficients fˆc (S) = ( j∈S Mc−1
) Âα(c,S) (where α(c, S)j = cj if j ∈ S and 0
j
2d
otherwise). Applying the classical Boolean Bohnenblust–Hille inequality [7] with p = d+1
to fc
and averaging over c ∼ Unif({1, . . . , K 2 − 1}n ), every multi-index α with |α| = d occurs with
probability (K 2 − 1)−d , so
(K 2 − 1)−d MB−dp

X


p
{±1}
|Âα |p ≤ Ec ∥fˆc ∥pp ≤ BH≤d ∥A∥op ,

|α|=d
d+1

{±1}

{±1}

d
2
1/d → 1 [7]
2
whence BH=d
MK ,B ≤ M√
B (K − 1) p BH≤d . Taking d-th roots and using (BH≤d )
yields B(K, B) ≤ MB K 2 − 1 ≤ K(K 2 − 1) (for improved O(K) bounds on B(K, B), see [8,
Theorem 2.1, Theorem 3.3, and Corollary 3.5]).

Part (c). For K = 2 and B = Pauli, every Pauli matrix
satisfies ∥Ea ∥op = 1, so MPauli = 1 and
√
√
the proof aboveimmediately
gives
B(2,
Pauli)
≤
3.
Plugging
K
=
2
and
B(2,
Pauli)
≤
3

into (23) yields 13 , √13 , establishing (24). Finally, for fixed d ≥ 2 and n ≥ 2, the lower bound
qBrn,2,Pauli (≤ d) ≥ 13 Br3n (≤ d) = Ωd (n−1/2 ) follows from [18, Theorem 5.5] and [6, Theorem 4.1].
X +Y +Z
For the matching upper bound, let Sj := j √j3 j act on qubit j; the operators S1 , . . . , Sn
commute pairwise and each satisfies Sj2 = I. Hence


2

n
2 X
Arot := I − 2 
Sj  =
n
j=1


1−

X
2
4
I− 2
Si Sj
n
n 1≤i<j≤n


2

is self-adjoint of Hamming degree 2 with eigenvalues 1 − 2 n1 nj=1 ϵj ∈ [−1, 1] (ϵj ∈ {−1, 1}),
P
attaining −1 so ∥Arot ∥op = 1. Since each pair Si Sj = 13 3a,b=1 σi,a σj,b contributes 9 · 3n4 2 = n122 to
the degree-2 coefficient ℓ1 -norm, the Bohr inequality on Arot requires
P


2
1−
n


n 12 2
1
2 6(n − 1) 2
.
+
r = 1− +
r ≤ 1 ⇐⇒ r ≤ p
2
2 n
n
n
3(n − 1)
!

Since Arot has degree 2 ≤ d, this yields qBrn,2,Pauli (≤ d) ≤ qBrn,2,Pauli (≤ 2) ≤ √ 1

3(n−1)

8

.

Formal Verification in Lean 4.36.0 and Zero-Float SymPy

Every universal combinatorial, algebraic, and discrete structural pillar underlying Theorems 3.1–
7.2 has been formalized in standalone, Mathlib-free Lean 4.36.0 (Init only, compiled with
-DwarningAsError=true) and independently cross-checked by an AST-audited zero-float SymPy
verification suite in the public MIT companion repository https://github.com/lluiseriksson/
quantum-bohr-radius-purity-duality.
18


8.1

Standalone Choice-Free Lean 4.36.0 Formalization (18/18 Theorems Audited)

The module lean/QuantumBohr.lean proves 18 theorems with zero sorryAx, zero native_decide,
and zero Classical.choice—as certified by running #print axioms on all 18 theorems in
lean/AuditAxioms.lean (3 theorems are literally axiom-free; 15 depend only on [propext,
Quot.sound]; note that docstrings in the repository number the five main theorems as Theorems 1–
5, corresponding to Theorems 3.1, 4.1, 5.1, 6.1, and 7.2 above):
• Universal all-n Purity–Weight-Enumerator Law (Theorem 3.1): the five lemmas purity_
weight_enumerator_identity, weightPoly_at_one_sub, purity_weight_enumerator_eval, puritySum_add,
and purity_bound_universal prove by structural induction over all n ∈ N, all weight tables
W : List Bool → Z, and all rational parameters y = p/q ∈ [0, 1] (0 ≤ p ≤ q) the exact binomial
purity identity and the universal purity ceiling q n Aψ (1, p/q) ≤ (q + (K − 1)p)n whenever every
P
partial-trace purity satisfies T ⊆S WT ≤ K |S| .
• Cauchy–Schwarz equalization and exact subcritical feasibility (Theorems 3.1–4.1): the lemmas
cs_equalization_nat, subcritical_rn_feasible (proving 2 ≤ K n for all K ≥ 2, n ≥ 1), and
√
qbr_improvement_factor_sq (axiom-free certification of (3 3)2 = 27 over [18, Remark 5.6]).
• Entanglement phase transition and S4 Weingarten algebra (Theorem 5.1): the six lemmas
parseval_tangency_identity, haar_beats_product_at_r1 (universal all-K ≥ 2 cleared-square integer
core 4K 3 < (K 2 + K)2 underlying (15)), s4_derangement_counts (axiom-free certification of
3 double transpositions and 6 four-cycles in S4 ), weingarten_fourth_moment_denom (universal
all-D ≥ 1 bound D(D + 1)(D + 2)(D + 3) > D2 (D + 1)2 ), bell_crossover_identity, and
haar_ratio_upper_core (certifying K + 1 < K + 4).
• Non-Hermitian collapse and homogeneous separation (Theorems 6.1–7.2): the four lemmas nonhermitian_collapse_qubit_margin, nonhermitian_collapse_qudit_margin, qubit_hom_strict_
tightening (axiom-free), and hom_strict_separation_all_K.
Scope note: the Lean formalization certifies these universal integer, discrete-inductive, and
algebraic pillars directly in Init without Mathlib, while the analytic steps (Schatten S1 –S∞ duality,
complex matrix partial trace, Haar integration, and Tropp’s Matrix Rademacher inequality) are
proved in full detail in Sections 3–7 and symbolically cross-checked in SymPy.

8.2

Zero-Float SymPy Verification Suite

The module scripts/verify_zero_float.py (enforced by tests/test_quantum_bohr.py, 6/6
tests passing in < 7 s) passes a strict AST audit verifying zero floating-point literals and zero
Python / (ast.Div) operators anywhere in the module. It symbolically verifies:
(1) The symbolic binomial purity identity for n = 1, 2, 3, the exact 2-qubit Schmidt weight
enumerator (1 + y)2 − 2ty(1 − y), the exact 3-qubit√GHZ and W deficits 3y(1 − y 2 ) and
8
2
K + 1;
3 y(1 − y ), and Cauchy–Schwarz equalization at c =
(2) Exact unitarity/purity of the n = 1, 2 magic-state reflections I − 2ρ⊗n
magic achieving Bohr sum
√
1/n
= 1 at rn = (2
− 1)/ 3, and the exact Householder basis rotation Qv = w for K = 2, 3, 4
(including full dense 3 × 3 matrix orthogonality QT Q = I3 at K = 2);
(3) Exact r = 1 Haar-vs-product inequality, K = 2 Parseval tangency, exact rHaar (K) closed
form, exhaustive 24-permutation S4 derangement classification, exact Beta(2n−1 , 2n−1 ) first
absolute moments for n = 1, 2, 3, and explicit SU (2) construction UQ = √i3 (X + Y + Z)
yielding 1 + 5r2 on the rotated Bell state;
(4) Exact singular-value√collapse of I + iεG1 for K = 2, 3, 4 and exact n = 1, K = 2 ℓ2 -Bohr
√ +Z ;
saturation by aI + i 1 − a2 X+Y
3
19


(5) Exact stationary point d = ln n with e−1/2 e1/2 = 1 cancellation and strict separation
K 2 − 1 ≥ 3 > 1 for K = 2, . . . , 10.

9

Open Problems

Our results leave three crisp open problems for future investigation:
L1 1. Exact critical point rc (K, B) of the entanglement phase transition. For every

maximal basis B, Theorem 5.1 pins the thermodynamic critical radius rc (K, B) to (K +
√

√

√ √ K
1)−1/2 , (1+K+1+
(for qubits, [0.57735, 0.75242]) and establishes the exact r = 1 limit
K) K+1


limn→∞ Mn,K,B (1)1/n = K 3/2 . Is rc (K, B) = rrig (K) = (K + 1)−1/2 , or does product-state
optimality survive strictly beyond (K + 1)−1/2 ? More generally, what is the exact asymptotic
growth rate limn→∞ Mn,K,B (r)1/n throughout the intermediate regime r ∈ (rrig (K), 1)?
2. Exact
constant for homogeneous quantum observables. Theorem 7.2(c) narrows
q
1 1 
n
√
√1
ln n qBrn,2,Pauli (hom) to 3 , 3 . Does the limit exist and equal 3 , or does the exponential
√1
growth of BH=d
M2 ,Pauli [15] force lim sup < 3 ?

3. Exact quantum Boolean radius of the fixed Gell–Mann basis GM(K) for K ≥ 3 and
n ≥ 2. For n = 1, Theorem 3.1(a)(iii) directly gives qBr1,K,B (all) = 1/L1 (B) for every basis
B. For n ≥ 2 and K ≥ 3, Theorem 4.1(a) brackets qBrn,K,GM (all) within < 10% for small K;
determining whether product states remain optimal in GM(K) at r = (21/n − 1)/L1 (GM(K))
would establish exact closed-form formulas for fixed GM(K) at all n ≥ 2.

Acknowledgments and Disclosure
The manuscript is released under CC-BY-4.0 and the accompanying Lean 4.36.0 and SymPy
verification repository under the MIT License. AI assistance (Google Antigravity) was used during
mathematical exploration, symbolic verification, Lean 4 formalization, and manuscript preparation;
all mathematical proofs, formal Lean theorems, and verification artifacts have been independently
audited and verified.

References
[1] F. Bayart, D. Pellegrino,p
and J. B. Seoane-Sepúlveda, The Bohr radius of the n-dimensional
polydisk is equivalent to (log n)/n, Adv. Math. 264 (2014), 726–746.
[2] L. Becker, J. Slote, A. Volberg, and H. Zhang, Approximating the operator norm of local
Hamiltonians via few quantum states, arXiv:2509.11979 (2025).
[3] H. P. Boas and D. Khavinson, Bohr’s power series theorem in several variables, Proc. Amer.
Math. Soc. 125 (1997), no. 10, 2975–2979.
[4] H. Bohr, A theorem concerning power series, Proc. London Math. Soc. (2) 13 (1914), 1–5.
[5] A. Defant, L. Frerick, J. Ortega-Cerdà, M. Ounaïes, and K. Seip, The Bohnenblust–Hille
inequality for homogeneous polynomials is hypercontractive, Ann. of Math. (2) 174 (2011),
no. 1, 485–497.
[6] A. Defant, M. Mastyło, and A. Pérez, Bohr’s phenomenon for functions on the Boolean cube,
J. Funct. Anal. 275 (2018), no. 11, 3115–3147.

20


[7] A. Defant, M. Mastyło, and A. Pérez, On the Fourier spectrum of functions on Boolean cubes,
Math. Ann. 374 (2019), no. 1–2, 653–680.
[8] L. Eriksson, Sharp Chromatic, Spectral, and Basis-Invariant Noncommutative Bohnenblust–
Hille Inequalities for Qudit Systems, AIRR.SCIENCE, ARR-2026-6Q7ZC60VX78X0BP3 (2026),
https://airr.science/papers/ARR-2026-6Q7ZC60VX78X0BP3/.
[9] H.-Y. Huang, S. Chen, and J. Preskill, Learning to predict arbitrary quantum processes, PRX
Quantum 4 (2023), 040337.
[10] L. Leone, S. F. E. Oliviero, and A. Hamma, Stabilizer Rényi Entropy, Phys. Rev. Lett. 128
(2022), no. 5, 050402.
[11] A. Montanaro and T. J. Osborne, Quantum Boolean functions, Chicago J. Theor. Comput.
Sci. 2010 (2010), Article 1.
[12] E. M. Rains, Quantum weight enumerators, IEEE Trans. Inform. Theory 44 (1998), no. 4,
1388–1394.
[13] C. Rouzé, M. Wirth, and H. Zhang, Quantum Talagrand, KKL and Friedgut’s theorems and
the learnability of quantum Boolean functions, Comm. Math. Phys. 405 (2024), 95.
[14] P. Shor and R. Laflamme, Quantum analog of the MacWilliams identities for classical coding
theory, Phys. Rev. Lett. 78 (1997), no. 8, 1600–1602.
[15] J. Slote, Dense Hamiltonians at the Parseval limit: the noncommutative BH constant is
exponential and the quantum FEI conjecture is false, arXiv:2608.01424 (2026).
[16] J. Slote, A. Volberg, and H. Zhang, Noncommutative Bohnenblust–Hille inequality for qudit
systems, arXiv:2406.08509 (2024).
[17] J. A. Tropp, User-friendly tail bounds for sums of random matrices, Found. Comput. Math.
12 (2012), no. 4, 389–434.
[18] A. Volberg and H. Zhang, Noncommutative Bohnenblust–Hille inequalities, Math. Ann. 389
(2024), no. 2, 1657–1676.

21
